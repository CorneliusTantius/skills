# Basics

What has to be right in any design. Picked from [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (MIT), put in our words, and cut to what comes up in this kind of work. For charts beyond bars, maps, native apps or another style, use that skill itself.

## Seen and reached

- Text has a contrast of at least 4.5 to 1, large text and signs 3 to 1. `--dim` on `--raised` is the lowest we go.
- Everything works with the keyboard, in the order it is seen. Real `<button>`, `<a>`, `<label>`, `<dialog>`, `<details>` before anything home-made.
- An icon alone in a button has an `aria-label`. An icon beside text is `aria-hidden`.
- Colour never says something alone.
- Headings go one level at a time. A picture that says something has an `alt`; one that does not has an empty one.
- When a state changes out of focus, a live region says it as a whole sentence, without moving the focus.

## Touched

- 44px on a phone, 8px apart. The area may be larger than what is drawn.
- What appears on hover can also be reached without one.
- It answers a tap within a tenth of a second: pressed, lit, or disabled while it works.
- No swipe or drag without a button that does the same.

## Filled in

- The label stays visible above the field. A placeholder is an example, not a label.
- Check a field when it is left, not while typing. The message is under it, and goes away as soon as it is right.
- The send button stays on and says what is missing. It is off only while it sends.
- A failed send loses nothing. Pasting always works, also for passwords. The right `type` and `autocomplete` are set.
- Leaving with something unsaved asks first; leaving with nothing changed never does.

## Laid out

- Spaces come from the scale: 4, 8, 12, 16, 24. Closer together means it belongs together.
- Lines of 60 to 75 letters. Long links and names break instead of pushing the page wide: `overflow-wrap:anywhere`, and `min-width:0` or `minmax(0,1fr)` around them.
- One scroll area at a time. What is fixed never covers what is focused.
- Pictures and late content have their space kept.

## Moved

- Only `transform` and `opacity`. Closing may be quicker than opening.
- It can be interrupted, and nothing waits for an animation to end before it works.
- One or two moving things in view. Anything that goes on longer than five seconds can be stopped, or is as small as a status light.

## Where we differ from it

- **No ring on controls:** they light up when focused, brighter than on hover, so you still see where you are. Links and everything else keep a ring, and so do websites for everyone.
- **No styles or palettes to pick from.** There is one look.
- **Icons without words are fine** for close, send and settings. Everything else has a word.
- **No toasts.** What happened shows where it happened.
