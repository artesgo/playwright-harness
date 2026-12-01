# playwright-harness

A framework-agnostic Playwright test harness. It shows your running app in an
iframe, lets you click elements to build Playwright steps, and writes the test
code for you.

The harness serves its own UI and proxies your dev server, so the app iframe is
same-origin and can be inspected - no framework integration, no app changes, no
dependencies.

The idea is to get more people writing e2e and making it easier.

## Usage

Start your app's dev server, then:

```bash
npx playwright-harness -- --app http://localhost:5173 --tests ./your-e2e-tests-directory
```

Open <http://localhost:5180/harness>.

| Option    | Default                 | Meaning                                          |
| --------- | ----------------------- | ------------------------------------------------ |
| `--app`   | `http://localhost:5173` | Your running dev server                          |
| `--port`  | `5180`                  | Port for the harness and the proxy               |
| `--tests` | `tests`                 | Directory searched (recursively) for `*.spec.ts` |

The iframe path is relative (so `http://localhost:5173/route`, will just show `/route`).

## Interface

There is no separate header. Everything lives in one panel, so the app keeps the
space and every control sits where it is used:

| Tab         | What it holds                                                                    |
| ----------- | -------------------------------------------------------------------------------- |
| **Actions** | The step builder, plus **Screenshot page** and **Record network** at the bottom.  |
| **Code**    | The generated test and its scenario name.                                         |
| **Tests**   | **Refresh tests** and every `*.spec.ts` found under the tests directory.          |
| **Harness** | Target URL, app path, **Load**/**Reload**, **Test IDs**, **Fade panel**, and the **Floating**/**Fixed** panel toggle. |
| **Pick**    | Quick toggle: start or stop picking elements (cursor icon).                       |
| **Record**  | Quick toggle: start or stop recording. It is icon-only in the floating panel.     |

**Pick** and **Record** are actions rather than views: clicking one starts or
stops it without moving you off the tab you are working in. The Record tab is
icon-only in the floating panel, and its label flies out on hover or keyboard
focus, so the tab strip stays compact.

**Fade panel** (Harness tab) makes the floating panel translucent while the
pointer is away and opaque while you use it. It is off by default and the choice
is remembered.

## What it does

- **Pick element** - press the **Pick** tab (or the inline **Pick** button) and
  click inside the app; the selector is filled in. It prefers the nearest
  `data-testid`, then `id`, then `name`, then a CSS path.
- **Record** - press the **Record** tab and use the app as normal: clicks, typing, keys
  and navigation become steps. Alt+click records `expect visible`, Shift+click
  records `expect text` from the element's text, Ctrl/Cmd+click records an
  element screenshot with an automatic path, and **Screenshot page** (in the
  Actions tab) captures the page. **Record network** also records the requests
  each action triggers, as `page.waitForResponse(...)` waits paired with that
  action. A click on a `<label>` is recorded against the control its `for`
  attribute names.
- **Selector typeahead** - lists every `data-testid` in the current page and
  filters as you type.
- **Test IDs** - outlines every `data-testid` element, stepping through a colour
  ramp per nesting level so overlaps stay readable.
- **Floating / Fixed** - the Harness tab toggle switches the panel between
  floating over the app and fixed beside it as a side nav, so nothing is covered.
  **Floating** is the default and the choice is remembered. See
  [Accessibility](#accessibility) for the keyboard details.
- **Steps** - `goto`, `click`, `fill`, `press`, `expect visible`, `expect text`,
  page and element screenshots, shown as readable summaries. The camera icon takes
  a page screenshot after the step, the framed icon turns on element picking and
  test ids so you can choose the element to screenshot after the step, and the dot
  sets a breakpoint before it. Both save under `<tests dir>/<suite>/` as
  `<step>-<testid>.png` (element shots add `-element`), where the suite is the
  spec file of the test loaded from the Tests tab. A `!` marks steps recorded at
  the same moment, such as a label and the control it forwards the click to.
  Drag a step between rows to reorder it, or use its ↑/↓ buttons (fully keyboard
  operable). Dropping above a group header moves the step out of the group, and
  dropping it into another group joins that group.
- **Replay** - runs the step list inside the iframe: navigations, clicks, fills,
  presses, assertions and recorded response waits, with a configurable delay
  between steps and find timeout for each step's element or expected text. Click the dot
  next to a step to set a breakpoint; replay pauses before it and **Continue**
  resumes. The current step is highlighted in the list, and a ring is drawn
  around the element about to be clicked or otherwise interacted with.
  Screenshots are skipped because Playwright is not running in the
  harness; a failed step stops the replay with a message.
- **Code** - the generated Playwright test. Screenshots use Playwright's own
  `page.screenshot({ path, fullPage: true })` and
  `page.locator(selector).screenshot({ path })`, so the test needs no helper
  file. The **Scenario name** field sets the test title and the screenshot
  folder, defaulting to `harness-test`.
- **Tests** - every `*.spec.ts` under the tests directory, with its test titles
  and source. **Load** turns a test's supported statements back into steps in the
  Actions tab and reports lines it could not represent (`getByRole`, waits,
  title/URL assertions). `test.step(...)` blocks load as collapsible groups,
  indented under their group name and collapsed by default. Click a group name to
  select it and new recordings are added to the end of that group; a collapsed
  group records outside it. Type a name in the field under the list and press
  **New group** (or Enter) to add an empty group at the bottom, selected and ready
  to record into; an empty group still appears in the generated test as an empty
  `test.step` block.

## Accessibility

The harness can be driven without a mouse.

- **Fixed mode** (the Harness tab toggle, remembered across reloads) docks the
  panel as a side nav beside the app, so the app is never covered. The tabs become
  a vertical icon rail just left of the panel, and each label flies out on hover or
  keyboard focus. Collapsing leaves a narrow rail of icons.
- The tab strip is a real `tablist`: Left/Right arrows move between tabs and
  Home/End jump to the first and last, with focus following the selection.
  **Pick** and **Record** are toggle tabs: they switch picking or recording on
  and off with click, Enter, or Space instead of changing panels.
- Toggle state is exposed to assistive technology: `aria-pressed` flips with the
  state, and the accessible name changes with it ("Pick element" → "Stop
  picking", "Start recording" → "Stop recording"). The icon-only Record tab
  keeps its floating label for sighted keyboard users.
- Replay draws a focus ring around the element it is about to use, and status
  messages use live regions: replay progress is announced, and keyboard step
  reordering announces the step's new position.
- Every step can be reordered from the keyboard with its ↑/↓ buttons, and every
  icon-only control has an `aria-label`.
- Collapsed tab labels never wrap, so values such as `Tests (5)` stay on one
  line.

## New Workflow

1. **Start** - Open the **Record** tab, and run through your test scenario as you would normally
2. **Actions** - the steps get populated as you test, with each step's action and selector being recorded
3. **Replay** - run the test to see if it still works or if there are steps that are flakey or excessive (it helps to pay attention while the steps are added)
4. **Code** - the generated Playwright test can be copied and saved as a new scenario

## Existing Workflow

1. **Load** - In the Tests tab, you can find existing tests and load them into the Actions tab
2. **Edit** - If something is not working (a selector has been updated or the flow has changed)
3. **Record** - Add additional steps to a scenario as needed

You may have your own tests already that aren't compatible with how this tool writes them. I prefer data-testid selectors for more robust tests.

## Things to be aware of

Certain components may cause multiple events to be triggered from a single click, for example, elements that toggle would toggle on in your testing, but in the replay it toggles on and immediately off.

## Notes

- The proxy forwards HTTP only. The app's HMR websocket will not connect through
  the harness, so edits reload only when you press **Reload** in the Harness tab.
- Requires Node 18+.

## License

MIT
