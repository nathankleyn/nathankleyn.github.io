---
layout: post
title: Moving A Team To TypeScript By Saying No
---

When I joined [Townhouse](https://townhouse.co.uk), I knew we'd need to revisit our technology choices quite early on. A lot of our code was JavaScript or Python, and none of that had any types, leading to easily avoidable issues all over the place.

At the start of 2024 we began building a new API which I saw as the perfect chance to change that and put a compiler to work for us. However, the team hadn't worked in a statically typed language before.

This is a record of how we transitioned to being fully typed with a team with no experience in it — and how I discovered that the most useful thing I could do along the way was to decide what we weren't going to use.

## Language Choice

Firstly we had to pick a language, which went something like this:

- **Rust?** I love it, but it's far too difficult for a team who are new to static types and it doesn't have a great web or async story yet.
- **JVM?** We considered Kotlin, since we already had an Android app written in it — but the tooling is slow, complicated, and we'd have needed a completely different set of tools for our frontend.
- **TypeScript?** A no brainer given the team has JS experience — except that I also wanted the best developer experience possible, and TypeScript is usually terrible at that. You need a compilation step, and a suite of brittle tools glued together on top of Node and NPM.
- **Deno?** It runs TypeScript directly, but I found it a bit weird and limited in what it could run.
- **[Bun](https://bun.sh)?** Oh, wow.

Bun runs TypeScript with no compilation step — save, and your change is there. It comes with the batteries included, since it includes a package manager and wicked fast test running. It runs most of what's already on npm, so we weren't giving much up to get all of that.

I was sold, so from then on everything else had to work with Bun.

## No Cleverness

TypeScript has an enormous number of features, and an excited team will happily try all of them at once — so before we wrote any code, I set some rules.

The first was no generics of our own, or certainly nothing cleverer than that. Whilst you can do amazing things with TypeScript's type system, they're hard to read, harder to write, and the error messages are arcane. When you're still getting used to the idea that functions have types at all, that's too much. I wanted everybody to be completely comfortable with the simple parts first.

## Strictly Strict Typing

Simple didn't mean unsafe, however. We banned `any` completely since a single `any` quietly switches off the checking for everything it touches.

We also explicitly assign types at every boundary, such as the parameters and return type of a method. Take for example:

```ts
type Salon = { name: string; openingHour?: number };
const openingHour = (salon: Salon): number => salon.openingHour;
```

The compiler complains in exactly the right place:

```text
error TS2322: Type 'number | undefined' is not
assignable to type 'number'.
```

This is borrowed from Rust, and it's one of my favourite things about it — Rust will happily infer the types _inside_ a function, but it makes you write them out in the signature, ensuring documentation and APIs are never fluid. Rust may have been too hard for us, but we could still borrow its best ideas.

Writing the type down turns it into a promise that the compiler will hold you to — when you're learning, this is a game changer.

## Looking For Frameworks

With the language and the rules settled, we needed a framework to write our API inside of.

Choosing Bun ruled out [AdonisJS](https://adonisjs.com) which was probably the closest thing there was to [Rails](https://rubyonrails.org) in Typescript — it was built for Node and [doesn't properly support Bun](https://github.com/oven-sh/bun/issues/4822).

We looked at [Next](https://nextjs.org) and [Nuxt](https://nuxt.com), and they're very capable, but each one brought significant complexity and boilerplate that we'd have to learn alongside the language. I knew one day we'd certainly wish we had some of it, but that day wasn't today.

Then we found [Elysia](https://elysiajs.com), which was made for Bun — this is a whole working server:

```ts
import { Elysia } from "elysia";

new Elysia()
  .get("/salons", () => [{ name: "Fitzrovia" }])
  .listen(3000);
```

That's not a lot to explain to somebody on their first day! But there was plenty more underneath which helped to make up our minds:

- **It's fully typesafe:** The types flow from your routes and schemas into your handlers, without you having to write them twice.
- **It hot reloads:** Together with Bun, a change is live as soon as you save it.
- **It's built on web standards:** Elysia follows [WinterCG](https://wintercg.org), so a handler deals with the same `Request` and `Response` that you'd find in a browser.
- **It could write our API docs for us:** Elysia can generate [OpenAPI](https://www.openapis.org) docs from your routes.

Since we were settling on a smaller framework without batteries included, we needed to bring in libraries to do the rest of the work.

For the database we started with [Prisma](https://www.prisma.io), but it has its own language for describing your tables, and you have to generate code from that before your types catch up. We soon swapped it for [Drizzle](https://orm.drizzle.team), where the tables are plain TypeScript. Change a column, hit save, and everything that used it wrongly lights up straight away.

We use [Zod](https://zod.dev) to parse everything on the way in and on the way out, and the types come for free:

```ts
const Salon = z.object({
  name: z.string(),
  openingHour: z.number().optional(),
});

type Salon = z.infer<typeof Salon>;
```

TypeScript's types disappear when your code runs, so they can't protect you from a request with the wrong thing in it — but with a schema at each edge, the strictness carries on past the compiler and out to the real world.

## Make Working A Joy

I poured a huge amount of effort into making local development _perfect_. When you're learning, the worst thing that can happen is to lose your morning to a broken setup, or to not know if the problem is your code or your laptop.

Firstly, I ensure everybody had the same environment. We created one [`Brewfile`](https://docs.brew.sh/Brew-Bundle-and-Brewfile) with everything you needed in it:

```ruby
brew "oven-sh/bun/bun"
brew "hivemind"
brew "postgresql@16", restart_service: true
brew "redis", restart_service: true
```

One `brew bundle` sets up a new laptop, and running it again brings an old one back into line.

Secondly, everything starts together and reloads when you save. We use a `Procfile` and [Hivemind](https://github.com/DarthSim/hivemind) for that:

```text
api: cd api && bun run --watch src/index.ts
web: cd web && bun run dev
```

## Enforce The Correctness

I asked for 100% test coverage from the start, with the goal to cover every possible branch of every function (both happy and sad). You can certainly write bad tests that reach 100% coverage, but it removes debate about whether a certain bit of code is worth testing.

We've also set out to turn the linter and compiler up as far as they'll go. We started with strict mode and the recommended lints, and a few weeks in I switched on nearly every rule that [Biome](https://biomejs.dev) has.

The nice thing about strict tools is that they're never personal — I'm sure we'd much rather all hear about a mistake from our editor straight away than from somebody in a review later.

## Shifting Over Slowly

The was already a fair bit of code running as Firebase functions, but we agreed from the start we wouldn't stop to rewrite it all. Instead, we moved one function at a time over to an endpoint in the new API until there was nothing left.

As we went, we took a moment to design a proper data model in PostgreSQL and move the data with it. For some of the moves where data was shared across multiple functions, we read from both places for a while:

```ts
const findSalon = async (
  id: string,
): Promise<Salon | undefined> =>
  (await findInPostgres(id)) ?? (await findInFirebase(id));
```

This is [expand and contract](https://martinfowler.com/bliki/ParallelChange.html) — add the new thing, move everything across while both still work, and only then remove the old thing. Each step is small, and you can stop at any point without breaking anything.

It was great for learning. Everybody got to practise on something small and real, over and over again, instead of waiting months for one terrifying launch.

## Rules Are For Now

The rules were never meant to last forever — in fact, I was the first to break one. After about five months, our database code had become so repetitive that a generic base class was clearly the simplest option now, so I wrote one.

Not long afterwards the team started to write generics of their own to stop us from mixing up different kinds of ID. By then they weren't clever features to try out, they were the answer to a problem we really had.

That's how I'd do it again. **Start with fewer features than you think you need and be very strict about those — then let the team outgrow them and correct them.**
