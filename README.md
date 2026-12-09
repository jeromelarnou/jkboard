# jkboard

**A free, minimal note board.** Notes on an infinite canvas, linked by lines, arrows and dashes.

**Live:** https://jkboard.youmyapp.com/

![jkboard screenshot](docs/screenshot.png)

## What it does

- **Infinite canvas.** Double-click anywhere to create a note. Drag a note onto another to link them.
- **Links.** Arrow in either direction, plain line, dashed or dotted. Standalone arrows with draggable end handles.
- **Organise.** Group, duplicate, stack, align and auto-fit notes. Press `S` (or `S+X`, `S+Y`) to spread notes apart from the centre one.
- **Style.** Shapes (cloud, bubble, imported SVG), outlines (single, dashed, double, zigzag, wave, thorny, imported SVG), colours and gradients, text size and alignment.
- **Draw.** Freehand drawing tool on the canvas.
- **Touch-friendly.** Two-finger pan, pinch to zoom, portrait layout for phones.
- **Open `.jk` file format.** Export and import boards as plain files.
- **AI import.** Generate a prompt from the app, paste it into the chat assistant of your choice, then import the answer as a new board or merge it into the current one.
- **Multilingual interface.**
- **Optional account** (Google sign-in).

## Tech

- Rust (axum) back end, JavaScript front end
- Deployed on Cloudflare Pages (D1 for accounts)

## How it is built

Product and design decisions are mine; implementation is done with Claude Code. Every change ships as a numbered, self-contained release (100+ so far, v0.1 to v1.12) with a written change request, so the history of decisions is as readable as the code.

## Status

Live and maintained. This repository documents the project.

## Author

Jérôme Larnou — [JK Design](https://youmyapp.com/), Paris.
