## SSG exercise (Part 4)

- **Folder path:** [`ssg-exercise/`](ssg-exercise/)
- **Generator:** Eleventy with Nunjucks
- **Pages to preview:** Home (`index.html`) and About (`about.html`)

Both pages are built from `src/_includes/base.njk` (shared layout) and
`src/_includes/footer.njk` (shared footer). Editing the footer once and
rebuilding updates both pages. The commands to install, build and preview are
in [`ssg-exercise/README.md`](ssg-exercise/README.md).

## Design note: the time-tips component

**What the visitor wants.** A student on the homepage wants a quick break from
planning: a time-blocking tip or a fun fact, without leaving the page or losing
their place. They also want to control how much text they see.

**Tracing one action: requesting a new cat fact**

1. **Control.** The visitor presses "Tell me something about cats", a native
   `<button>` inside the `<time-tips>` element. Its `click` listener calls
   `loadFact()`.
2. **Start of request.** `loadFact()` returns early if a request is already
   pending. Otherwise it disables the button and sets the `role="status"` line
   to "Loading a cat fact...".
3. **API request.** `fetch()` sends a GET request to
   `https://catfact.ninja/fact` with an `Accept: application/json` header and
   an 8 second timeout.
4. **Defensive checks.** The code checks `response.ok`, parses the JSON, then
   checks that `fact` is a non-empty string and `length` is a finite number.
   Anything else counts as a failure.
5. **DOM update.** On success the fact is written with `textContent` (never
   `innerHTML`), the detail line shows the fact number and the API's `length`
   value, and the button label changes to "Tell me another".
6. **Cleanup.** A `finally` block re-enables the button after success or
   failure, so the visitor can keep going.

**What the visitor sees**

- **While waiting:** the button is disabled and the status line reads
  "Loading a cat fact...". Screen readers announce it because the line has
  `role="status"`.
- **On success:** the new fact replaces the old one and the status reads
  "Fact N loaded."
- **On failure:** the previous fact stays on screen, the status explains the
  problem (network, timeout, server error, invalid JSON, or unexpected data),
  and the button reads "Try again". Pressing it retries without a reload, and a
  successful retry replaces the error message.

**Related behavior.** The "Hide details" button outside the component toggles
the `compact` attribute, which hides the extra detail lines. The choice is saved
in `localStorage` under `hw5-time-tips-mode`, restored on load through the same
function the button uses, and falls back to the expanded default if storage is
blocked or holds an unrecognized value. The component takes its colors from CSS
custom properties set in `styles.css`, so it follows both site themes. With
JavaScript off, the widget shows a text fallback and the rest of the site still
works.