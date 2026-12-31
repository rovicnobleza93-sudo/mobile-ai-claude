# Design rules

The aim is an app that looks like someone made it for one person, not a template.

## Every screen
- One job per screen. The most important thing is the biggest thing.
- Left-aligned text. Main buttons at the bottom, where a thumb reaches.
- One typeface, Nunito. Contrast comes from size and weight.
- Plain words on buttons: say what happens.
- Color must mean something. No purple gradients, glass cards, glows, emoji icons or rows of matching cards.
- Text contrast at least 4.5 to 1. Touch targets at least 48 dp. Must hold up at large text sizes.

## Wake-up screen
- The screen is the room light. It starts nearly black (`#17110B`) and steps up to daylight yellow (`#FFD23F`) as you ignore it.
- Text is lamp color (`#F6DDB5`) on dark, ink (`#17110B`) on bright.
- The biggest things are the time and the words being spoken.
- "I'm awake" is a full-width button you can hit half asleep. Snooze is quieter, below it.

## The rest of the app
- Home shows what is coming up first, then one button to talk to the AI. Tools are a plain list. Google's demos stay folded away.
- Daylight yellow is only for the main button and, on dark, for accents. On white, accents are amber (`#7A4A00`), because yellow text on white can't be read.
- New features get a row on Home when they work, not before.
