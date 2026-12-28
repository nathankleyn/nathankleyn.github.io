---
layout: post
title: What I Learned Building A B2B Product In Three Months
---

In early 2023 we launched [Fuse](https://financialit.net/news/lending/b2b-credit-decisioning-tool-fuse-offers-lenders-clearer-insights-and-97-accuracy) at Pave, a product which helps lenders make fairer decisions using Open Banking data. We built it from scratch in three months, with a team who until then had mostly worked on a consumer app.

Some of the decisions we made to get there worked really well. Others I would not make again! Here are the three I think about the most.

## Get One Slice Working First

When we started, we didn't know if anything we were planning would actually work. Would the insights be any good? Would a lender find them useful?

So we spent as much of our time as we could on getting a few of the highest value features and insights working end-to-end. Only then did we move on to correctness and maintainability.

That order can feel uncomfortable if you care about quality, but **there's no point in carefully polishing something you're about to throw away**. The biggest risk wasn't that our code would be messy, it was that we'd spend three months building the wrong thing beautifully.

The important part is that the second step really does have to happen. "We'll tidy it up later" only works if later is part of the plan!

I would do this again in a heartbeat.

## Buying Isn't Always Quicker Than Building

Selling to businesses means handling organisations, their users and how they all log in. We didn't want to build that at the same time as everything else, so we paid for [Auth0](https://auth0.com) and its B2B features.

We did this with our eyes open: we knew that if we grew, we'd be massively priced out of it and would have to replace it. That seemed like a fair trade for the time it would save us.

Except it probably didn't save us much time at all! The integration turned out to be really hard, and there were a lot of cases that we were forced to cover whether we needed them yet or not.

That is, **we had accepted the cost of replacing it later in return for a saving that never really arrived**.

If I did it again, I would reach for something open-source instead. And before choosing to buy anything to save time, I'd build the most awkward part of the integration first — it's a much better guide to how long the rest will take than the pricing page is.

## Start With Types

Our frontend was written in [Vue](https://vuejs.org), and we started it in plain JavaScript. Some of the team came from a Ruby background and were really against using TypeScript, and we went without it.

I feel strongly now that this was a mistake. We had to fix a _lot_ of stupid null and type bugs that only existed because we didn't have it from the start.

Take for example something like this:

```js
const monthlyIncome = (applicant) =>
  applicant.income.monthly.toFixed(2);
```

This looks fine, and works fine, right up until you meet somebody with no income to report. With TypeScript, you have to say that this can happen:

```ts
type Applicant = {
  income: { monthly: number } | null;
};

const monthlyIncome = (applicant: Applicant) =>
  applicant.income.monthly.toFixed(2);
```

And with `strict` turned on, the compiler refuses to let you forget about it:

```text
error TS18047: 'applicant.income' is possibly 'null'.
```

The argument against types was that they slow you down when you're prototyping. And that's true, they _do_! But so does fixing the same kind of bug over and over again, and on balance I think the effort is well worth it.

## Which Corners To Cut

Looking back, we were right to cut corners, but we didn't always pick the right ones.

Leaving features out was cheap, as we could always add them later. Leaving types out was expensive, because we paid for it a little bit every single day.

So if you're about to build something in a hurry, **cut what you build before you cut the tools that help you build it**.
