---
layout: post
title: Making An Accessible Design System For My iOS Apps
---

I recently built two small iOS apps which share a design system ([Yeastimate](https://yeastimate.nathankleyn.com/) to work out how much yeast to put in pizza dough, and [Grindsight](https://grindsight.nathankleyn.com/) to remember how I ground my coffee for my pour-over last time and tell me what to change next time) and I thought it might be interesting to write down some of the accessibility based decisions I made behind it.

![Three iPhone screens side by side. Yeastimate shows 0.37 grams of yeast, Grindsight shows a grind of 24 clicks, and Grindsight's brew timer says to pour to 150 grams.](/public/images/design-system/apps.png)

## Visual Hierarchy

I tried to start my design with a single rule: **the answer is the most important piece of information**. Each app is really a single question with a single answer, and so the answer should be the biggest thing. Everything else on the screen exists either to change that number, or to tell you what to do with it.

A few other rules kind of just fell out of this, and the fact we deal mainly with numbers:

* **Monospace numbers:** Numbers then won't jump around as you change them, and it makes both apps feel a bit more like the fancy scales they are immitating.
* **There is only one accent colour in use:** It's saved for the few things that really matter, like the needle on the ruler — otherwise, when everything is highlighted, nothing is.

## Give Colours Jobs

I ensure no view in either app knows any of the hex codes I use by naming all my colours after the job they do:

```swift
Text(input.label)
  .words(15)
  .foregroundStyle(.secondaryInk)
```

Since I express each colour as a pair (one for light and one for dark), I get dark mode more or less for free.

One consideration with colours is that Web Content Accessibility Guidelines (WCAG) asks for a contrast ratio of at least 4.5:1 for normal text, and 3:1 for large text. The orange I originally chose came out at 4.41:1 on white, which is close, but close isn't a pass — so that orange is only allowed on large numbers and graphic and there is a second, darker orange (6.17:1) for small text like warnings.

As some people with accessibility needs can't rely on colour for any information it's giving, all my warnings have words and an icon, and successes get a tick as well as a tinted number.

## Large Text May Need A Different Layout

It's tempting to think of supporting Dynamic Type as letting your fonts get bigger. That works at teh start, but once we reach the largest sizes text starts getting truncated all over the place.

So at the accessibility sizes, I don't scale the layout and instead swap it for a completely different one:

```swift
if dynamicTypeSize.isAccessibilitySize {
  rows
} else {
  tiles
  ruler
}
```

The tiles and ruler are swapped to a simple list, and every input is given its own big plus and minus buttons.

![Grindsight at the standard text size, with a grid of tiles and a ruler, next to Grindsight at a much larger text size, with a list of inputs that each have plus and minus buttons.](/public/images/design-system/large-text.png)

## Making A Custom Controls Feel Good

The sliders are my favourite part of both apps — when you slide them, they tick as they go past each notch, a lot like the zoom dial in the iPhone camera. The first version was a hand-rolled drag gesture, but it felt dead — I realised it lacked momentum which lost the "iOS" feeling.

To fix it, it's now just a normal `ScrollView`, so I get the real behaviour without having to imitate it. The only custom part is making sure that it always lands exactly on a notch:

```swift
func updateTarget(
    _ target: inout ScrollTarget, context: TargetContext
) {
    let notch = (target.rect.origin.x / spacing).rounded()
    target.rect.origin.x = notch * spacing
}
```

The ticks are haptic too, and they carry information — a light tick for each step, a firmer one for a labelled notch, and a solid thud when you hit the end of the range. It means you can feel roughly where you are without even looking.

Unfortunately, as beautiful as this is, this slider means absolutely nothing to people with accessibility needs using VoiceOver — thankfully, SwiftUI lets you describe what a control is:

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

This makes sure it's announced as something adjustable, and allows you to swipe up or down to change it. The `spoken(value)` part ensures that what gets read out is "24 hours" and not "24h" as is drawn on the screen. Similarly, the plus and minus buttons for the grind are called "Coarser" and "Finer", because "plus" isn't much help if you don't already know the scale.

If you'd rather not slide anything at all, the plus and minus buttons do everything the slider does — a gesture should never be the only way to do something.

## Let iOS Be iOS

I tried to be opinionated about the content and boring about everything else — sheets, menus, text sizes and scrolling all come from the system, and so they get new behaviour when iOS does.

This does means I had to learn the system's quirks, though. For example, I wanted a small grey heading at the top of a dropdown menu, which ideally would be as simple as this:

```swift
Section("Grinder units") {
  Picker("Grinder", selection: $grinder) {
    // ...
  }
  .pickerStyle(.inline)
}
```

Unfortunately, the heading silently never appears — an inline `Picker` seems to make a section of its own, and mine gets removed along the way. Swapping the `Picker` for a `Toggle` per option gives you the same items, but the heading shows up.

## Conclusion

When you're building something small, writing the design system down can help immensely in the future, even if it's only for you. I built both apps with a lot of help from [Claude](https://claude.com/claude-code), and having the rules already written down in the repo made it much easier to generate new features, but harder to quietly drift away from the core design principles.

As part of this process, I'd start with accessibility rather than leaving it until the end. Nearly every decision I made for it — bigger targets, clearer words, more contrast, more than one way to do things — made the apps better for me too, whilst I standing in my kitchen with flour all over my hands!
