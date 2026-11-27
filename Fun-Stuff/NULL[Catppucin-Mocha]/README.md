# NULL — Catppuccin Mocha

A ten-level, offline browser ARG. No computer required.

## How to play

1. Open `index.html` in any modern Android or desktop browser.
2. Read the page. Look at what is printed, what is repeated, and what is deliberately not printed.
3. When you believe you have the answer, type it into the **address bar**, followed by `.html`.
   - The answer is an exact filename. Capital letters matter.
   - It lives in the same folder as the puzzle you are reading.
   - If the name is wrong, the browser will show its normal missing-page error. That is part of the game.
4. On the success screen, press **CONTINUE** to reach the next puzzle.

There is no answer box, no verification script, and no automatic redirect. The address bar is the interface.

## Fair play

- Every answer can be found using only what is visible on the page, or by selecting text with your finger.
- Some pages contain text coloured exactly the same as the background. Press and hold the blank area, then drag to select it. It is ordinary selectable text.
- No page requires viewing source code, browser history, DevTools, downloads, external websites, or online decoders.
- Encodings (binary, Morse, acrostic) are explained on the page before you need them.

## Structure

Folder names are deliberately cryptic and do not describe the order of the game. The `CONTINUE` link on each success page is the only navigation you need.

## Offline

Everything is local. There are no external stylesheets, scripts, fonts, images, audio tracks, or network calls. Copy this folder to a phone and open `index.html` directly from the file manager.

## Colour scheme

Catppuccin Mocha values from `Color-Pallete.md` in the repository root: background #1e1e2e, text #cdd6f4, links #89b4fa, headings #cba6f7, success #a6e3a1.

## CBSE Code 165 compliance (Class X, 2026–27)

Verified against the official CBSE curriculum document for Computer Applications, Subject Code 165:
`cbseacademic.nic.in/web_material/CurriculumMain27/SecPart1/Computer_Applications_SecP1X_2026-27.pdf`

**HTML whitelist used:** `html`, `head`, `title`, `body` (`bgcolor`, `text`, `link`, `vlink`, `alink`), `br`, `h1`, `p`, `b`, `font` (`color`, `size`), `a` (`href`).

**CSS whitelist used (internal `<style>` blocks with simple element selectors):** `background-color`, `color`, `font-family`, `font-size`, `text-align`, `margin`.

**Not used:** JavaScript, forms, `<div>`, `<span>`, CSS Grid/Flexbox, pseudo or class selectors, animations, transitions, `padding`, `position`, `display`, `visibility`, SVG, Canvas, HTML5 APIs, external files, frameworks, build tools.

**Documented exception:** two `<meta>` declarations in each `<head>` (`charset` and `viewport`). They are not listed in the syllabus tag table, but they are document declarations rather than scripting or APIs, and without `viewport` Android browsers scale the page down and make the puzzle text unreadable. No other exceptions exist.

## Audit

- All twenty puzzle/success pages use the whitelist above.
- Each answer file is in the same folder as its puzzle page.
- Every `CONTINUE` link targets an existing local HTML file.
- Invisible text uses `#1e1e2e` on `#1e1e2e` and remains selectable.
