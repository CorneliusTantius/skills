# Websites, READMEs and banners

Same taste, but here one thing may be big. An app is quiet all over; a website is quiet around one strong picture.

## The picture

- Take it from the product: its name, its mark, what it really does. If you could swap it into another product's page, it is the wrong one.
- **Pixel art fits this taste:** one colour, few pixels, a clear shape. Draw it on a grid of 32 or less and keep it as SVG paths of whole squares.
- It can live a little: wings that move, an eye that follows the pointer, light from above that breathes. One moving thing on a screen, slow, and still when the system asks for less motion.
- Let it come back smaller further down and mean something there. Seraphim has six wings, so each of its six parts lights up one of them.
- No gradients for decoration, no glass, no stock pictures, no violet.

## The page

1. **First screen:** what it is in one sentence as the heading, two lines about it, the main button and one quiet one, and one plain fact ("Free, MIT license"). All of it fits a phone's first screen.
2. **The real thing at work,** built in HTML with the app's own styles and a believable small story, not a screenshot in a frame. It may play once when it comes into view. Without scripts or motion it just shows how it ends.
3. **What makes it different,** with one real example for each step.
4. **What else it has,** six things at most, one sentence each.
5. **How to get it,** the real commands with a copy button.

Around 300 words. Each section looks different from the one before because its content is, not for variety. Content is at most 1200px wide, both edges the same all the way down.

## Type

- Text in the system font, 17px. Headings in `assets/pixel.woff2` if the product has something of pixels about it: one pixel of it is a tenth of the font size, so use 20, 30, 40, 50, 60 or 80px, with `-webkit-font-smoothing:none`. It has the basic letters, digits and common signs, nothing with accents.
- Otherwise the system font in 600, large and tight. No web font for the sake of it.

## README

- Little text, more to see: a banner with the mark, a picture of the thing in use, the commands, then the features as small icons with a line each.
- Details go in a guide of their own, linked at the end.
- What moves is an SVG with CSS inside, since GitHub runs no scripts. Give it a `<title>`, and `@media(prefers-reduced-motion:reduce)`.
- For links in chats, a still PNG of 1280 by 640.

## Before it goes out

- No private names, addresses or real data in a picture or an example.
- Say only what is true today. No invented numbers, customers or quotes.
- Every link opens, nothing loads from someone else's server, and there is a title, a description and a picture for sharing.
