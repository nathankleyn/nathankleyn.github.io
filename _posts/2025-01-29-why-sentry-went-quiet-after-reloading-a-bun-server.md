---
layout: post
title: Why Sentry Went Quiet After Reloading A Bun Server
---

I recently noticed that some errors from a [Bun](https://bun.sh) server were turning up in [Sentry](https://sentry.io) with almost nothing attached to them. There was no URL, no headers and no trace — just an error and a stack trace, which isn't much to go on!

It turned out to be a small bug in Sentry's Bun SDK, and fixing it led me to a much more surprising one in its tests.

## Reproducing It

The culprit was `reload`, which lets you swap the handler of a running Bun server without restarting it:

```ts
const server = Bun.serve({
  async fetch(_req) {
    throw new Error("Sentry knows all about me");
  },
  port: 3000,
});

server.reload({
  async fetch(_req) {
    throw new Error("Sentry knows very little about me");
  },
});
```

You might think you never call `reload`, but your framework may well be doing it for you. [Elysia](https://elysiajs.com), for example, does so once it has finished compiling your routes.

## Why It Happens

Sentry adds its instrumentation by replacing `Bun.serve` with a [`Proxy`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy), so that it can wrap your `fetch` handler before Bun sees it:

```ts
Bun.serve = new Proxy(Bun.serve, {
  apply(serveTarget, serveThisArg, serveArgs) {
    instrumentBunServeOptions(serveArgs[0]);
    return serveTarget.apply(serveThisArg, serveArgs);
  },
});
```

This works nicely for the first handler. But `reload` is a method on the server that `Bun.serve` _returns_, so the second handler never goes anywhere near that `Proxy`. **The new handler replaces the wrapped one, and Sentry's instrumentation goes with it.**

## The Fix

My first thought was to wrap the returned server in a `Proxy` as well. Sadly, this doesn't work: Bun checks internally that it has been given a real server, and a `Proxy` around one doesn't count.

Instead, we can leave the server alone and replace only its `reload` method:

```ts
const server = serveTarget.apply(serveThisArg, serveArgs);

const originalReload = server.reload.bind(server);
server.reload = (serveOptions) => {
  instrumentBunServeOptions(serveOptions);
  return originalReload(serveOptions);
};

return server;
```

Note the `bind`: without it, `originalReload` would lose track of which server it belongs to.

## The Tests That Couldn't Fail

So far, so good! But when I came to add a test, I found that **none of the existing tests in that file were actually checking anything**.

They all looked something like this:

```ts
client.on("spanEnd", (span) => {
  expect(spanToJSON(span).status).toBe("ok");
});

await fetch("http://localhost:22114/");
```

Can you see the problem? The `expect` is inside the callback. If `spanEnd` never fires then the `expect` never runs, and a test which checks nothing passes. In this case the event wasn't firing at all, so everything was green!

The solution is to only _collect_ the value in the callback, and to check it outside:

```ts
let generatedSpan: Span | undefined;

client.on("spanEnd", (span) => {
  generatedSpan = span;
});

await fetch(`http://localhost:${port}/`);

if (!generatedSpan) {
  throw "No span was generated in the test";
}

expect(spanToJSON(generatedSpan).status).toBe("ok");
```

With the tests really running, two more problems appeared. They all shared one port, and as a Bun server stops in the background, a test could end up talking to the previous test's server. The Sentry client set up in another test file was also leaking into these ones.[^1]

[^1]: I worked around this one by giving both files the same tracing settings, rather than isolating them properly. I said so in the pull request, as I didn't know the codebase well enough to be sure of the right fix.

## What To Take From This

[The fix](https://github.com/getsentry/sentry-javascript/pull/15148) is out now in version 8.52.0 of `@sentry/bun`, so if you use Bun with Sentry, it's well worth upgrading.

But even if you don't, go and search your own tests for an `expect` inside a callback. **Before you trust a test, make sure you have seen it fail!**
