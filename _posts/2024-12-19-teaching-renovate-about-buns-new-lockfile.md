---
layout: post
title: Teaching Renovate About Bun's New Lockfile
---

I really like [Bun](https://bun.sh), but its lockfile has always been a bit of a pain — `bun.lockb` is a binary file, so when a dependency changes the diff in your pull request tells you precisely nothing.

Thankfully, that's finally changing — Bun now has [a text-based lockfile called `bun.lock`](https://bun.sh/blog/bun-lock-text-lockfile) which becomes the default in Bun 1.2. You can opt in early in your `Bunfig.toml`:

```toml
[install]
saveTextLockfile = true
```

There was just one problem — [Renovate](https://github.com/renovatebot/renovate) didn't know about the new format.

## A Single Missing Character

Renovate finds the files it should manage using a regular expression for each package manager — for example, for Bun, it looked like this:

```ts
  fileMatch: ['(^|/)bun\\.lockb$'],
```

As this regex only matched on `.lockb`, if you switched to the new lockfile, Renovate no longer recognised your project as a Bun project.

The fix thankfully was one of the smallest I've ever made:

```ts
  fileMatch: ['(^|/)bun\\.lockb?$'],
```

There was a second check for the exact file name when Renovate extracts your dependencies, which needed to be changed to accept both names too:

```ts
if (
  !(
    matchesFileName(matchedFile, 'bun.lockb') ||
    matchesFileName(matchedFile, 'bun.lock')
  )
) {
  logger.warn({ matchedFile }, 'Invalid bun lockfile match');
  continue;
}
```

And that's it — Rennovate can now work with text lock files for Bun 1.2+. This works because Renovate doesn't actually parse the lockfile itself — it updates your `package.json`, runs `bun install`, and commits whatever changed, but lets Bun do all of the hard work.

## Prove It Works

The [the pull request with the fix](https://github.com/renovatebot/renovate/pull/33189) is almost entirely tests, as I wanted to ensure every existing lockfile test was run against both formats.

However, those tests use a mocked file system, and Renovate's maintainer quite rightly asked to see it working on a real repository. I therefore made [a small example project with a text lockfile](https://github.com/nathankleyn/bun-renovate-text-lockfile-test), ran my version of Renovate against it, and [saw it opened a pull request](https://github.com/nathankleyn/bun-renovate-text-lockfile-test/pull/2) which correctly updated both `package.json` and `bun.lock`.

The change was merged around two hours after I opened it, and is out now in Renovate 39.74.0.

## You Can Do It Too

It would be easy to assume that a project as big as Renovate must already have somebody working on a gap like this, and that adding support for a new file format must be a huge job. For me, it was a healthy reminder to always take a look at the code before you write off being able to help.
