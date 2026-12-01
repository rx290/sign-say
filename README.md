# Sign and Say

A small, phone-friendly survey page. People read 12 everyday home situations and answer two things for each:

1. What they would say to a voice assistant, in their own words (English, Urdu script, Roman Urdu or a mix).
2. Which hand gesture they would use (picked from picture buttons, or described in their own words).

It is a single static `index.html`, hosted on GitHub Pages. No framework, no build step, no sign in.

## What is collected

* Optional age band and optional first language.
* Per situation: the typed command, the language it was written in, and the chosen gesture.
* Gestures are stored as fixed ids (`swipe_left`, `swipe_right`, `swipe_up`, `swipe_down`, `push`, `pull`, `rotate_cw`, `rotate_ccw`, `pinch`, `circle`, `palm_hold`, `palm_tilt`, `clap`, `knock`, `finger_rub`, `lift`, `none`), or `other: <free text>`.

Nothing else. No name, email, phone number, student ID, location, audio or device fingerprint is collected, and the page sets no cookies of its own. The language is pre-selected only when the text contains Urdu script; the person can always change it.

## Privacy

Taking part is voluntary and every question can be skipped. Answers are used only for research on a gesture and voice command system and are published only in anonymised form. An unsent draft and any answers waiting for internet are kept in the browser's local storage on that phone only, and are cleared once sent or when the next person starts.

## Where answers go

On "Send" the page posts the answers to the existing Google Form (`formResponse` endpoint), so they land in the same responses sheet as answers given through the form itself. If the phone is offline, the answers are queued in local storage and sent automatically the next time the page is opened with internet.

## How to export

Open the form's linked responses sheet, then File > Download > Comma separated values (.csv). Each row is one person; columns follow the form order (age, first language, then language / what would you say / gesture for situations 1 to 12).
