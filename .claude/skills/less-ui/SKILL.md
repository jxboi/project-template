---
name: less-ui
description: Use when building, restyling, reviewing or cleaning up any app or web UI, or when asked to deslop a screen, so it doesn't look AI-generated.
---

# Less UI

Apply these rules to every screen you build or change. Default to minimal. Show more only when the user needs it to decide or act on that screen.

`docs/design.md` and the approved screens in `docs/mockups/` win over these rules.

## Rules

1. **No colored left borders.** Don't put a colored strip on cards or rows as decoration. Use color only when it means something.
2. **Delete extra text.** Remove any text the user can act without, such as helper lines, welcome messages and repeated facts. Let the design carry the message.
3. **Never nest modals.** Don't open a modal from a modal. Give a new task its own page.
4. **Write plain copy.** Name things literally: "Storage", not "Room to breathe". No slogans or cute headings.
5. **Critique it, then delete more.** Before showing a screen, look for what can go, remove it, then look once more. Keep anything a feature in `features.json` needs.
6. **Badges are for exceptions.** Badge only what the user must notice, such as "Delayed". Normal states get plain text or nothing.
7. **No layout shift.** Reserve space for images, loading, hover and selected states so nothing jumps.
8. **Make the full row clickable.** If a row opens something, the whole row is the target, not a small "View" link. Show that it's tappable without needing hover.
9. **Study real apps.** Before designing a screen, look at how great products handle the same one, starting with Apple, Airbnb and Netflix. Borrow the pattern, not the look. If you can't view them, say so instead of guessing.
10. **Use one skeleton.** Show a single loading state that matches the final layout, then the content. Don't chain spinners and skeletons or flash an empty state.
11. **No glows or gradients.** Use flat color on cards, buttons and backgrounds.
12. **Emoji are not icons.** Use one consistent icon set for navigation, rows and buttons.
13. **No fake live dots.** Show a live dot only on something happening right now.
14. **No eyebrow labels.** Drop the small pill or caps line above a heading. Start with the heading.
15. **Fix the scrollbar.** Replace the chunky default scrollbar with a slim one that fits the design. Scrolling must still work and be easy to notice.
16. **Buttons name the action.** "Send invite", not "Submit", "OK" or "Let's go!".
17. **Use fewer font sizes.** Two or three per screen is usually enough. Show importance with weight and color first.
18. **Avoid unusual characters.** No ¶, §, decorative dashes or trailing dots in interface text.
19. **Don't invent numbers.** No made-up user counts, ratings or results. Use the sample data in `docs/first-slice.md` and show the real product instead.
20. **Reuse components.** The same kind of choice gets the same control everywhere. Check what the project already has before making a new one.

## Cleaning up an existing screen

1. Render the screen and look at it. Don't judge from code alone.
2. Check it against each rule and fix what breaks one.
3. Render it again at the size people will use, phone first for consumer apps.
4. Report what changed in a few lines, plus anything that needs a decision.
