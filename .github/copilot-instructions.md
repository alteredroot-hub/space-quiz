# Copilot instructions

## Project shape

The app is a self-contained static page in `index.html`: markup, CSS, quiz data, and browser-side behavior all live together. There is no package manager, build step, test runner, or linter configured; open `index.html` directly in a browser to run it.

## Quiz flow

- Keep question content in the `questions` array. Each `correct` value is the zero-based index of its answer.
- `renderQuestion()` creates the answer buttons; `selectAnswer()` handles feedback, score, and progress; `showResults()` displays the final result. Keep changes consistent across this flow and the restart handler.
- The app uses native buttons, live regions, and explicit focus handoff. Preserve keyboard access and announcements when changing quiz interactions.

## Styling and preferences

- Use the CSS custom properties in `:root` for shared colors; keep their dark-mode counterparts in `@media (prefers-color-scheme: dark)`.
- Motion starts from `prefers-reduced-motion` and can be overridden with the Motion button. Keep new animation respectful of the `data-motion="reduced"` state.
- Keep the page responsive; the existing compact-layout breakpoint is 520px.

## Validation

There are no automated test or lint commands. Verify UI changes by opening `index.html` in the integrated browser and exercising answer feedback, score/progress, results, replay, keyboard focus, and the motion toggle as relevant.
