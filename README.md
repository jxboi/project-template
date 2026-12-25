# Project template

The starting point for a new product idea: a vision, design rules, mock-ups, a feature list with checks, and three roles that build it without needing approval at every step. It comes from Price Bodyguard and Basket Buddy.

## Start a new project

1. On GitHub, press "Use this template" and create the new repo.
2. In a chat with Claude, talk the idea through and give it the repo's name. Ask it to fill in the template.
3. When you are happy with the screens and `docs/first-slice.md`, create a Claude Project, point it at the repo and send the prompt below as the first message.

### The prompt that starts the build

Sending it lifts the hold and starts the build straight away.

```
Go, start building. This lifts the hold in CLAUDE.md.

Read CLAUDE.md and build this project from features.json, then the roadmap. Run one builder thread at a time, and use fresh threads for the verifier and the judge. Start threads and merge without asking me. Keep going until the roadmap is finished. Only message me for a decision that is truly mine, or when the first slice is ready to try.
```

## How Claude fills it in

Everything to replace is marked `FILL:`. Work in this order, with the owner, and do not move on until each step feels right.

1. **Vision** (`docs/vision.md`). Start from one person and one pain. Say what the product will never be. Check claims about the market on the web and link them.
2. **Mock-ups.** Show two or three different versions of a screen side by side and let the owner pick by number. Write every rejected idea under "Tried and dropped" in `docs/design.md`, with the reason.
3. **Design rules** (`docs/design.md`). Write down what the choices have in common. Keep product reasons in the vision and looks in the design rules.
4. **Pictures.** Save each approved screen in `docs/mockups/` at 390×844, named in order, such as `1-open.png`. Put working copies in `docs/mockups/play/`.
5. **First slice** (`docs/first-slice.md`). The smallest version that works from start to finish on sample data. List what is out. Give exact sample numbers and check that they add up.
6. **Features** (`features.json`). One small feature each, in an order where nothing needs a later one. Every check is something a person can see or do in the running app.
7. **The rest.** `docs/roadmap.md`, `docs/for-owner.md`, `docs/decisions.md` and the top of `CLAUDE.md`. Mark choices the owner has not seen as not reviewed.
8. **Last.** Search for `FILL:` and make sure nothing is left, apart from the mention in the "on hold" section of `CLAUDE.md`. Replace this README with one about the project: what it is, what is sample data, and how to run it. Give the owner the starting prompt in the chat, because it goes with this README.

Leave the build on hold. Only the owner starts it.

### Working copies of mock-ups

Mock-ups made on a Claude design canvas (`.dc.html` files) only run inside Claude. To make them open in any browser, copy each to `docs/mockups/play/` as `.html`, then:

- change `<x-dc>` to `<template data-mockup>`, and `</x-dc>` to `</template>`
- remove the `support.js` line, and add `<script src="mockup.js"></script>` just before `</body>`
- point the links at the new file names

`mockup.js` fills in values and `<sc-for>` loops. It does not handle `<sc-if>`.
