---
layout: post
title: One Design System, Two Tiny iPhone Apps
---

I recently built two small iPhone apps to solve two very specific problems I have in the kitchen. [Yeastimate](https://yeastimate.nathankleyn.com/) works out how much yeast to put in pizza dough, and [Grindsight](https://grindsight.nathankleyn.com/) remembers how I ground my coffee last time and tells me what to change next time.

They share a design system, and I thought it might be interesting to write down some of the decisions behind it — especially the accessibility ones, because they ended up shaping far more of the design than I expected!

![Three iPhone screens side by side. Yeastimate shows 0.37 grams of yeast, Grindsight shows a grind of 24 clicks, and Grindsight's brew timer says to pour to 150 grams.](/public/images/design-system/apps.png)

## An Instrument, Not An Illustration

The very first version of Yeastimate was far too cartoony. It was friendly, but it got in the way of the only thing you actually open the app for: a number.

So I started again from one rule: **the number is the picture**. Each app is really a single question with a single answer, and so the answer gets to be enormous. Everything else on the screen exists either to change that number, or to tell you what to do with it.

A few other rules fell out of this:

* **Numbers are monospaced, words are not.** Digits don't jump around as you change them, and it makes both apps feel a bit like a measuring instrument.
* **There is one accent colour.** It's orange for yeast and teal for coffee, and it's saved for the few things that really matter, like the needle on the ruler. If everything is highlighted, nothing is!
* **Say what to do.** "Use 37 ml of yeast water" is much more useful than "0.37 g is below the recommended minimum".

I wrote all of this down in a `README.md` which lives next to the code, and any change to the design has to update it in the same commit. That turned out to be the most valuable bit of the whole exercise — by the time I got to the second app, most of the decisions had already been made.

## Colours Have Jobs, Not Names

No view in either app knows what a hex code is. Colours are named after the job they do, and always come as a light and dark pair:

```swift
Text(input.label)
    .words(15)
    .foregroundStyle(.secondaryInk)
```

This gives you dark mode more or less for free, but it also means you can check every pairing _once_ and then stop worrying about it. The Web Content Accessibility Guidelines ask for a contrast ratio of at least 4.5:1 for normal text, and 3:1 for large text.

My orange comes out at 4.41:1 on white. That's so close! But close isn't a pass, so that orange is only allowed on large numbers and graphics, and there is a second, darker orange (6.17:1) for small text like warnings.

Colour is also never the only signal. A warning has words and an icon, and a good cup of coffee gets a tick as well as a teal number.

## Large Text Is A Different Layout

It's tempting to think of supporting Dynamic Type as letting your fonts get bigger. That works for a while, but at the largest sizes a neat little grid of tiles becomes a neat little grid of truncated words.

So at the accessibility sizes, **I don't scale the layout, I swap it for a different one**:

```swift
if typeSize.isAccessibilitySize {
    rows
} else {
    tiles
    ruler
}
```

The tiles and ruler become a simple list, where every input has its own big plus and minus buttons. It's the same app with the same features, just arranged for somebody who needs it to be bigger.

![Grindsight at the standard text size, with a grid of tiles and a ruler, next to Grindsight at a much larger text size, with a list of inputs that each have plus and minus buttons.](/public/images/design-system/large-text.png)

The one thing that doesn't scale is the big number — at 132 points, I think it has done enough [^1].

## Making A Custom Control Behave

The ruler is my favourite part of both apps. You slide it under a fixed needle, and it ticks as it goes past each notch, a lot like the zoom dial in the iPhone camera.

The first version was a hand-rolled drag gesture, and it felt completely dead. The fix was to stop being clever: underneath, it's now just a normal `ScrollView`, so I get the real iOS momentum without having to imitate it. The only custom part is making sure that it always lands exactly on a notch:

```swift
func updateTarget(
    _ target: inout ScrollTarget, context: TargetContext
) {
    let notch = (target.rect.origin.x / spacing).rounded()
    target.rect.origin.x = notch * spacing
}
```

The ticks are haptic too, and they carry information: a light tick for each step, a firmer one for a labelled notch, and a solid thud when you hit the end of the range. You can feel roughly where you are without even looking.

Of course, a drawing of a ruler means absolutely nothing to VoiceOver. Thankfully, SwiftUI lets you describe what a control _is_, rather than what it looks like:

```swift
.accessibilityElement()
.accessibilityLabel(label)
.accessibilityValue(spoken(value))
.accessibilityAdjustableAction { direction in
    switch direction {
    case .increment: value = measure.value(atStep: index + 1)
    case .decrement: value = measure.value(atStep: index - 1)
    @unknown default: break
    }
}
```

Now it's announced as something adjustable, and you swipe up or down to change it. Note the `spoken(value)` in there: on screen I write "24 h", but what gets read out is "24 hours". Similarly, the plus and minus buttons for the grind are called "Coarser" and "Finer", because "plus" isn't much help if you don't know which way your grinder goes!

And if you'd rather not slide anything at all, the plus and minus buttons do everything the ruler does. **A gesture should never be the only way to do something.**

## Let iOS Be iOS

With such a strong style of its own, it would've been easy to rebuild everything from scratch. Instead, I tried to be opinionated about the content and boring about everything else: the sheets, menus, text sizes and scrolling all come from the system, so they get new behaviour when iOS does. There are no third-party dependencies in either app.

You do have to learn the system's quirks, though. I wanted a small grey heading at the top of a menu, which should be as simple as this:

```swift
Section("Grinder units") {
    Picker("Grinder", selection: $grinder) {
        // ...
    }
    .pickerStyle(.inline)
}
```

It compiles, it runs, and the heading silently never appears! An inline `Picker` seems to make a section of its own, and yours gets lost along the way. Swapping the `Picker` for a `Toggle` per option gives you the same ticks, and the heading shows up.

## What I'd Do Again

If you're building something small, I'd really recommend writing the design system down, even if it's only for you. I built both apps with a lot of help from [Claude](https://claude.com/claude-code), and having the rules in the repo made it much harder to quietly drift away from them.

But mostly, I'd start with accessibility rather than leaving it until the end. Nearly every decision I made for it — bigger targets, clearer words, more contrast, more than one way to do things — made the apps better for me too, standing in my kitchen with flour all over my hands.

[^1]: It does shrink if it has to, so that a longer number never gets cut off.
