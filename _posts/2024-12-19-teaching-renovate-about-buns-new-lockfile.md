---
layout: post
title: Teaching Renovate About Bun's New Lockfile
---

I really like [Bun](https://bun.sh), but its lockfile has always been a bit of a pain: `bun.lockb` is a binary file, so when a dependency changes the diff in your pull request tells you precisely nothing.

Thankfully, that's changing! Bun now has [a text-based lockfile called `bun.lock`](https://bun.sh/blog/bun-lock-text-lockfile), which becomes the default in Bun 1.2. You can opt in early in your `bunfig.toml`:

```toml
[install]
saveTextLockfile = true
```

There was just one problem — [Renovate](https://github.com/renovatebot/renovate) didn't know the new file existed.

## One Missing Character

Renovate finds the files it should manage using a regular expression for each package manager. For Bun, it looked like this:

```ts
fileMatch: ['(^|/)bun\\.lockb$'],
```

That is, **if you switched to the new lockfile, Renovate no longer recognised your project as a Bun project**. With the new format about to become the default, a lot of people were going to run into this.

The fix is one of the smallest I've ever made:

```ts
fileMatch: ['(^|/)bun\\.lockb?$'],
```

There was a second check for the exact file name when Renovate extracts your dependencies, so that needed to accept both names too:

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

And that's it! Renovate doesn't parse the lockfile itself: it updates your `package.json`, runs `bun install`, and commits whatever changed. **Because Bun does all of the hard work, Renovate only needs to know which file to look for.**

## Proving It Works

Most of [the pull request](https://github.com/renovatebot/renovate/pull/33189) is actually tests, as I wanted every existing lockfile test to run against both formats.

But those tests use a mocked file system, and Renovate's maintainer quite rightly asked to see it working on a real repository. So I made [a tiny public project with a text lockfile](https://github.com/nathankleyn/bun-renovate-text-lockfile-test), ran my version of Renovate against it, and [it opened a pull request](https://github.com/nathankleyn/bun-renovate-text-lockfile-test/pull/2) updating both `package.json` and `bun.lock`.

The change was merged around two hours after I opened it, and is out now in Renovate 39.74.0.

## Send The Small Fix

It's easy to assume that a project as big as Renovate must already have somebody working on a gap like this, or that adding support for a new file format must be a huge job. Take a look at the code before you decide!

And if you do send a fix, **include a real example that a maintainer can click on**. Mine was tiny, but it answered the only question that really mattered: does it work?
