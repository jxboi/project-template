---
name: less-ui
description: Use when building, restyling, reviewing or cleaning up any app or web UI, or when asked to deslop a screen, so it doesn't look AI-generated.
---

# Less UI

Apply these rules to every screen you build or change. Default to minimal. Show more only when the user needs it to decide or act on that screen.

`docs/design.md` and the approved screens in `docs/mockups/` win over these rules.

## Rules

1. **No colored left borders.** Don't put a colored strip on cards or rows as decoration.
2. **Delete extra text.** Remove any text the user can act without, such as helper lines, welcome messages and repeated facts. Let the design carry the message.
3. **Write plain copy.** Name things literally: "Storage", not "Room to breathe". No slogans or cute headings.
4. **Critique it, then delete more.** Before showing a screen, look for what can go, remove it, then look once more. Keep anything a feature in `features.json` needs.
5. **Badges are for exceptions.** Badge only what the user must notice, such as "Delayed". Normal states get plain text or nothing.
6. **No layout shift.** Reserve space for images, loading, hover and selected states so nothing jumps.
7. **Make the full row clickable.** If a row opens something, the whole row is the target, not a small "View" link. Show that it's tappable without needing hover.
8. **Study real apps.** Before designing a screen, look at how great products handle the same one, starting with Apple, Airbnb and Netflix. Borrow the pattern, not the look. If you can't view them, say so instead of guessing.
9. **No glows or gradients.** Use flat color on cards, buttons and backgrounds.
10. **No fake live dots.** Show a live dot only on something happening right now.
11. **No eyebrow labels.** Drop the small pill or caps line above a heading. Start with the heading.
12. **Fix the scrollbar.** Replace the chunky default scrollbar with a slim one that fits the design. Scrolling must still work and be easy to notice.
13. **Use fewer font sizes.** Two or three per screen is usually enough. Show importance with weight and color first.
14. **Avoid unusual characters.** No ¶, §, decorative dashes or trailing dots in interface text.
15. **Don't invent numbers.** No made-up user counts, ratings or results. Use the sample data in `docs/first-slice.md` and show the real product instead.
16. **Reuse components.** The same kind of choice gets the same control everywhere. Check what the project already has before making a new one.
17. **Never use the sparkles icon.** Not even for AI features. Name the action, such as "Summarize", or pick an icon that shows what it does.
18. **Use color only for meaning.** Color marks what needs attention, such as "Water today". Everything else, including icons and their backgrounds, stays neutral.
19. **One primary button.** Fill only the main action on a screen. Keep the other buttons quiet.
20. **Use fewer borders.** Never put a box inside a box. Separate things with space first, then a thin line if that isn't enough.

## Cleaning up an existing screen

1. Render the screen and look at it. Don't judge from code alone.
2. Check it against each rule and fix what breaks one.
3. Render it again at the size people will use, phone first for consumer apps.
4. Report what changed in a few lines, plus anything that needs a decision.
