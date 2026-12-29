---
layout: post
title: Why Sentry Went Quiet After Reloading A Bun Server
---

Recently we had issues where errors happening within a [Bun](https://bun.sh) server were turning up in [Sentry](https://sentry.io) with almost nothing attached to them. There were no URLs, no headers and no trace — just an error and a stack trace, which isn't much to go on!

It turned out to be a small bug in Sentry's Bun SDK, and fixing it led me to a discovering issues in their tests along the way.

## Reproducing It

I managed to track down that errors would not be caught after `reload` had been called, which is what lets you swap the handler of a running Bun server without restarting it:

```ts
const server = Bun.serve({
  async fetch(_req) {
    throw new Error("Sentry will see me");
  },
  port: 3000,
});

server.reload({
  async fetch(_req) {
    throw new Error("Sentry won't see me");
  },
});
```

You might not call `reload` yourself, but your framework may do it for you — for example, [Elysia](https://elysiajs.com) calls it once it has finished compiling your routes.

## Why It Happens

Sentry adds instrumentation by replacing `Bun.serve` with a [`Proxy`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) object, using it to wrap your `fetch` handler before Bun uses it:

```ts
Bun.serve = new Proxy(Bun.serve, {
  apply(serveTarget, serveThisArg, serveArgs) {
    instrumentBunServeOptions(serveArgs[0]);
    return serveTarget.apply(serveThisArg, serveArgs);
  },
});
```

This works fine for the first handler. However, once `reload` is called, the new handler replaces the wrapped one, and Sentry's instrumentation evaporates with it.

## The Fix

My first idea was to simply wrap the returned server in a `Proxy` as well. Unfortunately, this didn't work — Bun seems to check internally that it has been given a real server, and a `Proxy` fails that check.

Instead, we can leave the server alone and replace only its `reload` method:

```ts
const server = serveTarget.apply(serveThisArg, serveArgs);

// This .bind is necessary, so that `oldReload` can be called directly but still know which server it belongs to
const oldReload = server.reload.bind(server);
server.reload = (serveOptions) => {
  instrumentBunServeOptions(serveOptions);
  return oldReload(serveOptions);
};

return server;
```

## The Tests That Couldn't Fail

So far, so good! But when I came to add a test, I found that none of the existing tests in that file were actually checking anything. They all looked something like this:

```ts
client.on("spanEnd", (span) => {
  expect(spanToJSON(span).status).toBe("ok");
});

await fetch("http://localhost:22114/");
```

Can you spot the problem? As the `expect` is inside the callback, if `spanEnd` never fires then the `expect` never runs — as a result, there were a bunch of tests which checked nothing and were falsely green.

The solution is to capture the value received in the callback, and then to use `expect` to check it outside:

```ts
let actualSpan: Span | undefined;

client.on("spanEnd", (span) => {
  actualSpan = span;
});

await fetch(`http://localhost:${port}/`);

if (!actualSpan) {
  throw "No span was generated in the test";
}

expect(spanToJSON(actualSpan).status).toBe("ok");
```

## What To Take From This

[The fix](https://github.com/getsentry/sentry-javascript/pull/15148) is out now in version 8.52.0 of `@sentry/bun`, so if you use Bun with Sentry, it's important to upgrade.

But even if you don't use Bun, go and search your own tests for an `expect` inside a callback — before you trust a test, make sure you have seen it fail!
