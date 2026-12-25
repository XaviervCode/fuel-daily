# Fuel Daily

A phone-first calorie and protein tracker, built as a single-page Claude artifact.

- Photograph or describe a meal and Claude estimates the items, calories and macros
- Quick add from a built-in list of Indonesian, Chinese and Western foods
- Daily calorie and protein gauges, streaks and achievements
- Weight and waist trends with small target adjustments

## Running it

Everything is in `index.html` (React and htm from a CDN, no build step).

The page relies on Claude's artifact runtime for storage (`db`), meal photos (`assets`) and estimates (`sample`). Opened outside Claude, for example on GitHub Pages, the interface loads but nothing can be saved or estimated.

The estimates are rough guesses, not medical advice.
