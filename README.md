# Blackout Quotes

Famous lines from 20th-century fiction (124 quotes in English, French and Dutch, each in its original language) type out one at a time in a glowing segment-display face at a random spot on screen. Each holds for five seconds, then gets redacted newspaper-blackout style, leaving a few words lit as a found poem before the next quote appears.

Live at [blackoutquotes.com](https://blackoutquotes.com). Sister site of [blackoutcode.dev](https://blackoutcode.dev).

Quotes are written in one of three media. Usually it's glowing machine type: one of six typefaces (14-segment, slanted segment, thin tube, 5×7 dot-matrix, Special Elite typewriter, VT323 terminal) and one highlight colour. Some quotes are chalk on a smeared blackboard instead (chalk scratches, the odd screech, coloured-chalk highlights), and some are fountain pen on laid paper (nib scratch, coloured-ink highlights, blacked out with a marker). The highlighted words survive the blackout either way. Add `?style=seg|slant|tube|dots|elite|vt|chalk|ink` to the URL to lock a typeface.

Click, tap or press Space to pause a quote: the panel shows the book and author, links to it on Open Library, and saves the full quote as a 1080×1350 PNG in its typeface and highlight colour (share sheet on phones). Escape or Resume carries on; S saves while paused.

On phones, a swipe in either direction blacks out the current quote and moves to the next. On desktop, → does the same and ← goes back through quotes already shown. Add `?lang=en`, `?lang=fr` or `?lang=nl` to the URL to show only one language.

Single static `index.html`, no build step. Deployed on Vercel. Edit the `QUOTES` array near the top of the script to change the quotes.
