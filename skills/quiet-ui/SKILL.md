---
name: quiet-ui
description: The person's own design taste, dark, silver and calm, for apps, dashboards, settings, chats, websites and READMEs. Use it whenever you build, restyle, polish or review anything they will look at, also when they only say "make a page", "fix the UI" or "make it modern". Brings ready styles, recipes for parts, and the rules behind them.
---

# Quiet UI

**What matters is lit. Everything else steps back.** Before you add something, ask what it takes attention from. When in doubt, leave it out.

What the person says wins over this, and so does the look a project already has: then take the behaviour from here and keep its colours. Make the smallest change that gets there.

## Start

- **An app or a tool:** copy `assets/quiet.css` in and build with its classes. In a project with Tailwind or components of its own, carry over the values of `:root` and the rules below, not the file.
- **A part of an app** (card, popup, settings, chat, usage bar): `references/parts.md` first.
- **A website, README or banner:** `references/website.md` first.
- **Before you say it is done:** the check at the end, and `references/basics.md` for forms, touch and accessibility.

## Look

- **Dark, neutral, silver.** Near black ground, two greys above it, one silver accent. Never a tint: no blue in the greys, no green or violet accent.
- **Colour only says how something is.** Muted green for done, yellow for at work, red for wrong or gone for good. They stay close to the silver, small (a dot, a word), and never stand alone: a word says it too.
- **One bright thing per view:** the main button is the only filled silver one. The rest is grey, or has no ground at all until you point at it.
- **Three greys make the order.** What it is: `--fg`. About it: `--dim`. Around it: a hairline. Not bigger type, not more boxes.
- **Hairlines, not shadows.** Only what floats over the page has a shadow. Radius 20 outside, 10 inside.
- **System font, few sizes:** 13, 15 and 22 in an app. Weight 500 or 600 for names. Numbers that change are tabular.
- **Icons are lines**, one set, 18px, in the colour of the text beside them. No emoji. The logo goes in the browser tab, not in the app.

## Attention

- **Say it once.** Two places that tell the same are one too many.
- **Short first, all of it on a tap.** A card shows its name, how it is, and at most three points of a few words. The rest is in a popup.
- **What is over shrinks.** Finished things fold to one faded line and can be opened again. Long text from the person folds too.
- **Their own words are quieter than the answer.** They know what they wrote.
- **A long page is folded groups with a count,** not a wall. When a settings page fills up, give the biggest group a tab of its own and put a thin line between the others.
- **Nothing jumps.** New things do not push away what is being read, and order stays as it was. If something is new out of sight, a small line says so and takes them there.
- **Update in place.** The same thing changes its card, it does not get a second one.
- **No settings, lists or history nobody asked for.** One general way beats two special ones side by side.

## Behaviour

- **A popup for reading and doing, not a drawer in the page.** Wide on a computer, up to 960px. From the bottom on a phone.
- **Ask before what cannot be undone,** in one sentence that says what is lost, with a button that names the act. Never ask otherwise.
- **Show that it works.** A dot that breathes, a row of dots for steps, a line that says what it is at. Never a silent wait, and never a percentage you do not know.
- **Soft and short.** 140ms for a touch, 260ms for what appears, both easing out. It rises 8px and fades in. Buttons press to .96. Nothing moves for show in an app, and nothing at all if the system says so.
- **A choice made here stays here.** Changing something for one chat or project does not change the default.
- **What cannot work says why, and what to do,** and its button does nothing.

## Phone

It is used on a phone as much as on a computer, so look at 390px first.

- 44px to tap, 16px text in fields, or the phone zooms in.
- The keyboard must not push the page around: `references/parts.md`, Keyboard.
- Popups come up from the bottom, near the thumb. Nothing scrolls sideways.
- If a bar is too full, what the person switches between stays and the app's name goes.

## Words

- Short, plain, said like a person would. A label is one or two words, a hint is one sentence.
- A button names what happens: "Delete memory", not "OK". The same thing has the same name everywhere.
- No sales talk, no exclamation marks, no "successfully", no text that explains the design.

## Check

Look at it, do not guess: 390, 820 and 1440px wide, with real, long and empty content.

- [ ] Squint: one thing stands out, and it is the right one.
- [ ] Remove one more thing. Does anybody miss it?
- [ ] No text is there twice, and no card has more than three points.
- [ ] Every colour is silver, grey, or says how something is.
- [ ] Loading, empty, failed, very long and finished all look meant.
- [ ] It can be used with only a keyboard, and you see where you are.
- [ ] On a phone: nothing sideways, everything tappable, the keyboard covers nothing.
