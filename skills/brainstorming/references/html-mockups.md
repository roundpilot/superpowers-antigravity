# HTML Mockups

For anything your human partner will look at and decide the look of: a
screen, a page, a layout, options that differ visually. An HTML mockup
shows real layout and readable text, so what they approve is what can be
built. No server, no setup, nothing to install.

## Write one file

- Path: `<project root>/.superpowers/brainstorm/<YYYY-MM-DD>-<topic>/<name>.html`.
  First, if `<project root>/.superpowers/.gitignore` is missing, create it
  with `write_to_file` containing the single line `*`, so mockups never
  land in a commit. Then create the mockup with `write_to_file`.
- One self-contained file: inline `<style>`, no external CSS, scripts,
  fonts or images, and no network requests. It must open straight from
  disk on any machine.
- Plain HTML and CSS. A few lines of inline script only when the idea is
  an interaction (a tab switch, an expanded panel); never for layout.
- Realistic content: real labels, plausible data, the actual words the
  screen would show. Lorem ipsum hides the decisions.

## Showing options

Put the options side by side in one file, each in its own card headed
with a big letter and a one-line name: **A — Sidebar**, **B — Top tabs**.
Two or three options; more is a menu, not a choice. Keep everything that
isn't the choice identical across cards, so the difference is the only
thing they see.

## Hand it over

Give the file as a clickable link, with one line on what to look at:

```
[mockups: navigation](file:///<absolute path>/navigation.html) — which layout, A, B or C?
```

In the 2.0 app the link opens in the built-in browser; elsewhere it
opens in their own browser. They answer in chat.

## Iterate

Change the file in place and say what changed; they refresh the page.
When they choose, keep the chosen card and drop the rest, so the file
ends as the record of the decision. Link the final mockup from the design
document.

## Not for

- Flows, sequences, structures: a Mermaid `flowchart` or `sequenceDiagram`
  in chat or in the design document.
- Mood, style or illustration (a hero image, an icon direction):
  `generate_image`.
- Requirements, scope, tradeoffs: text.
