# melon

## Understand row spacing when adding features

The feature grid in [main.css](practice-startkit/styles/main.css) combines `flex-wrap`, `gap: 10px`, and `justify-content: space-between`. The 10px gap is a minimum; remaining width is distributed between cards on each flex line. If a new card produces a sparse final row, inspect its line separately from the full rows. Use a start-aligned layout or explicit grid columns if consistent column alignment is desired.
