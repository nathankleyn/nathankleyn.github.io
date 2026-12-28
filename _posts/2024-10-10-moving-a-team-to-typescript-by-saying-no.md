---
layout: post
title: Moving A Team To TypeScript By Saying No
---

When I joined [Townhouse](https://townhouse.co.uk), a lot of our code was JavaScript or Python, and none of that had any types. The team knew both languages well, but most of them hadn't worked in a statically typed one before.

At the start of 2024 we began building a new API, which was the perfect chance to change that. This is how we did it, and the most useful thing I did along the way was to **decide what we weren't going to use**.

## What's This Bun Thing?

First, I had to pick a language. It went something like this:

- **Rust?** I love it, but it's far too hard for a team who are new to static types.
- **Something on the JVM?** We did consider Kotlin, as we already had an Android app written in it. But the tooling is slow and complicated, which makes everything you build cost more, and we'd have needed a completely different set of tools for the frontend.
- **JavaScript?** The obvious choice, as everybody could use what they already knew. But I really wanted types.
- **TypeScript, then!** Except that I also wanted the best developer experience possible, and TypeScript is usually terrible at that. You need a compilation step, and a pile of tools glued together on top of Node and npm.
- **Deno?** It runs TypeScript directly, but I found it a bit weird, and limited in what it could run.
- **What's this [Bun](https://bun.sh) thing?** Oh, wow.

Bun runs TypeScript with no compilation step: you save, and your change is there. **It comes with the batteries included** too, as it installs your packages and runs your tests. It also runs most of what's already on npm, so we weren't giving much up to get all of that.

I was sold, and from then on everything else had to work with Bun.

## No Clever Types

I was ready for some pushback on TypeScript, but there was hardly any: everybody was eager to get going! That left me with a different problem. TypeScript has an enormous number of features, and an excited team will happily try all of them at once.

So before we wrote any code, I set some rules. The first was no generics of our own, and definitely nothing cleverer than that. You can do amazing things with TypeScript's type system, but they're hard to read, harder to write, and the error messages are harder still.

If you're still getting used to the idea that a function has a type at all, that's too much. I wanted everybody to be comfortable with the simple 90% first.

## No Any, And No Guessing At The Edges

Simple didn't mean loose, however. We banned `any` completely, as one `any` quietly switches off the checking for everything it touches.[^1]

We also wrote out the types at every boundary, such as the parameters and return type of a method, instead of letting TypeScript infer them. Take for example:

```ts
type Salon = { name: string; openingHour?: number };

const openingHour = (salon: Salon) => salon.openingHour;
```

This compiles, but it really returns `number | undefined`, and nothing here tells you that. The surprise turns up later, in whichever file happens to use it.

If we say what we meant instead:

```ts
const openingHour = (salon: Salon): number => salon.openingHour;
```

Then the compiler complains in exactly the right place:

```text
error TS2322: Type 'number | undefined' is not
assignable to type 'number'.
```

That is, **writing the type down turns it into a promise that the compiler will hold you to**. When you're learning, an error next to the mistake is worth ten somewhere else.

I learned this one from Rust, and it's one of my favourite things about it. Rust will happily infer the types _inside_ a function, but it makes you write them out in the signature. TypeScript leaves that up to you, so we made it a rule. Rust may have been too hard for us, but we could still borrow its best ideas!

[^1]: Okay, _nearly_ completely. There are a handful left where a library gave us no sensible choice, and each one needs a comment explaining itself.

## Looking For Rails

With the language and the rules settled, we needed a framework. And I should confess something: I love [Rails](https://rubyonrails.org), and what I really wanted was Rails in TypeScript. I was so surprised that I couldn't find it!

I researched the heck out of this. Needing Bun ruled out [AdonisJS](https://adonisjs.com), which is probably the closest thing there is, but is built for Node and [doesn't properly support Bun](https://github.com/oven-sh/bun/issues/4822).

That still left a lot to try, including [Next](https://nextjs.org) and [Nuxt](https://nuxt.com). They're very capable, but each one brought complexity and boilerplate that we'd have to learn alongside the language, and far too often it felt like I was writing Java. I knew that one day we'd probably wish we had some of it, but that day wasn't today.

What I love most about Rails isn't any one feature, though. It's that it was [designed to make programmers happy](https://rubyonrails.org/doctrine#optimize-for-programmer-happiness), and **that was the vision I sold the team on: developer happiness first**.

So if we couldn't have Rails, we could at least have [Sinatra](https://sinatrarb.com)! That's how [Elysia](https://elysiajs.com) feels to me, and it was made for Bun. This is a whole working server:

```ts
import { Elysia } from "elysia";

new Elysia()
  .get("/salons", () => [{ name: "Fitzrovia" }])
  .listen(3000);
```

That's not a lot to explain to somebody on their first day! But there was plenty more underneath which helped to make up our minds:

- **It's fully typesafe.** The types flow from your routes and schemas into your handlers, without you having to write them twice.
- **It hot reloads.** Together with Bun, a change is live as soon as you save it.
- **It's built on web standards.** Elysia follows [WinterCG](https://wintercg.org), so a handler deals with the same `Request` and `Response` that you'd find in a browser. What you learn carries over, and you're less tied to one framework.
- **It could write our API docs for us.** Elysia can generate [OpenAPI](https://www.openapis.org) documentation from your routes, practically for free. This felt really important to us when we were choosing.

Then we brought in the parts of Rails that we missed as libraries, one at a time. The test for each was the same: **is it just TypeScript?**

For the database we started with [Prisma](https://www.prisma.io), but it has its own language for describing your tables, and you have to generate code from that before your types catch up. We soon swapped it for [Drizzle](https://orm.drizzle.team), where the tables are plain TypeScript. Change a column, hit save, and everything that used it wrongly lights up straight away.

[Zod](https://zod.dev) passed the same test. We use it to parse everything on the way in and on the way out, and the types come for free:

```ts
const Salon = z.object({
  name: z.string(),
  openingHour: z.number().optional(),
});

type Salon = z.infer<typeof Salon>;
```

TypeScript's types disappear when your code runs, so they can't protect you from a request with the wrong thing in it. With a schema at each edge, **the strictness carries on past the compiler and out to the real world**.

## Make Running It A Joy

I poured a huge amount of effort into making local development _perfect_. When you're learning, the worst thing that can happen is to lose your morning to a broken setup, and then not know if the problem is your code or your laptop.

First, everybody has the same environment. We keep one [`Brewfile`](https://docs.brew.sh/Brew-Bundle-and-Brewfile) with everything you need in it:

```ruby
brew "oven-sh/bun/bun"
brew "hivemind"
brew "postgresql@16", restart_service: true
brew "redis", restart_service: true
```

Then one `brew bundle` sets up a new laptop, and running it again brings an old one back into line.

Second, everything starts together and reloads when you save. We use a `Procfile` and [Hivemind](https://github.com/DarthSim/hivemind) for that:

```text
api: cd api && bun run --watch src/index.ts
web: cd web && bun run dev
```

**You learn by trying things, so make trying things as quick as you can.**

## Let The Tools Be Strict

I asked for 100% test coverage from the start, covering both the happy path and the sad one. You can certainly write bad tests that reach 100%, but it takes away the debate about whether _this_ bit of code is worth testing.

We've also turned the linter and compiler up as far as they'll go. We didn't get all the way there on day one: we started with strict mode and the recommended lints, and a few months in I switched on nearly every rule that [Biome](https://biomejs.dev) has. I wish I'd done it sooner, as it's so much easier when there's less code to fix!

The nice thing about strict tools is that they're never personal. It's much better to hear about a mistake from your editor straight away than from me in a review the next day.

## Moving Over Slowly

We already had a lot of code running as Firebase functions, and we never stopped to rewrite it all. We moved one function at a time over to an endpoint in the new API, until there was very little left.

Where we could, we took the chance to design a proper data model in PostgreSQL and move the data as well. For some of it, we read from both places for a while:

```ts
const findSalon = async (
  id: string,
): Promise<Salon | undefined> =>
  (await findInPostgres(id)) ?? (await findInFirebase(id));
```

This is a form of [expand and contract](https://martinfowler.com/bliki/ParallelChange.html): add the new way, move everything across while both work, and only then remove the old one. Each step is small, and you can stop at any point without breaking anything.

It was great for learning, too. **Everybody got to practise on something small and real, over and over again**, instead of waiting months for one terrifying launch.

## Rules Are For Now

The rules were never meant to last forever. In fact, I was the first to break one! After about five months, our database code had become so repetitive that a generic base class was clearly the simplest option left, so I wrote one.

Not long afterwards, the team were writing generics of their own to stop us from mixing up different kinds of ID. By then they weren't clever features to try out, they were the answer to a problem we really had.

That's how I'd do it again. **Start with fewer features than you think you need, be very strict about those, and let the team outgrow the rules.**
