# Parts

The classes are in `assets/quiet.css`. `guide.html` beside `SKILL.md` shows them all.

## Card

For work that goes on, or a thing with a state. Never a box around just any text.

```html
<article class="card">
  <div class="top"><i class="light busy"></i><button class="open">Make the menu photos small</button><small>Working · 1 min</small></div>
  <div class="steps" role="img" aria-label="Step 3 of 5"><i class="on"></i><i class="on"></i><i class="now"></i><i></i><i></i></div>
</article>
```

- At work: steps, and one line that says what it is at. Done: at most three points of three to seven words each, facts first ("Every photo is 4 MB"). Over: `.over`, one line, faded.
- The name is the button and the whole card can be tapped. A second button on it needs `z-index:1`, or it cannot be reached.
- A card takes the width of what it says something about, about 88% of a column, not all of the screen.
- Write the points when the thing finishes and save them. Never make them anew when the page loads.

## Popup

```html
<dialog class="modal" closedby="any" aria-label="Menu photos"><header><h2>Menu photos</h2><button class="button quiet icon" aria-label="Close">…</button></header><div class="body">…</div></dialog>
```

- Open it with `showModal()`. The browser then does the focus, Escape and the click beside it; where `closedby` is missing, close it when the `<dialog>` itself is clicked.
- The name stays at the top while the body scrolls. An action for the whole thing goes up there too.
- What is in it: the full answer first. What was asked, and how it was done, folded below.
- No popup out of a popup, except to ask before something is lost.

## Asking first

`.modal.small`: the question as title, one sentence on what is lost, two buttons of the same width in `.choice`. The safe one is quiet and comes first; the other names the act: "Clear chat". Only for what cannot be brought back. If it can be undone, do it at once and offer undo.

## Settings

- A popup with tabs at the left, as one wrapped row on a phone. A tab holds one subject. Order: what is changed most, first.
- A row is a name at the left and its value or control at the right. It saves when changed, without a button. Tell only if that failed.
- What follows from elsewhere says so in the choice itself: "Same as main: Opus".
- Many of the same thing: a `.list`, closed, with a count ("shop · 12"). Open shows them.
- Things you connect (accounts, services): one "Add" button, then pick which, then how. The list below shows what is connected. Do not make a person know what it runs on.

## Amounts

- Bars, one under the other, each with its name at the left and the number at the right above it: `.meter` with `--used:42%`. A limit also says when it starts anew. Red only when it is full.
- Bars before any other chart. Write the number, do not make them read it off an axis.

## Chat

- The person's words at the right, in a bubble that nearly blends into the ground. Answers at the left with no bubble.
- The field at the bottom grows with its text up to 40% of the height. Enter sends, Shift+Enter makes a line, and Enter while a word is being composed (Japanese, Chinese) does not send.
- A line above the field says what is new or at work out of sight, and takes them there.
- Whatever an answer shows besides text (choices, rows, bars, files, a diagram) goes under it, in the same width. A choice disappears once it is made.

## Keyboard

On a phone the keyboard lies over the page, and `100dvh` does not know. Follow what is really seen:

```js
const seen = window.visualViewport;
function fit() {
  if (!seen || seen.scale > 1.01) return; // zoomed in by hand
  document.documentElement.style.setProperty("--seen", `${seen.height}px`);
  document.documentElement.style.setProperty("--seen-top", `${seen.offsetTop}px`);
}
seen?.addEventListener("resize", fit); seen?.addEventListener("scroll", fit); fit();
```

```css
#app{position:fixed;inset:var(--seen-top,0) 0 auto;height:var(--seen,100dvh);display:grid;grid-template-rows:auto minmax(0,1fr) auto}
```

Pad the field by `max(var(--s4),env(safe-area-inset-bottom))`, and look at it with the keyboard open: it sits right on top, no gap.

## Waiting, nothing, wrong

- Waiting: `.shape` in the size of what comes, for what loads. `.dots` for an answer being written.
- Nothing yet: one line that says what will be here, and the button that starts it. No drawing.
- Wrong: right where it happened, in `--danger`, what went wrong and what to do now. It stays until it is solved, and what was typed stays too.
