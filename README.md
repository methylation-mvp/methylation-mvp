# Methylation data requests: MVP, on made-up data

One self-contained page that shows how the lab's data-request tool works. Every person, project,
folder and id in it is invented; no participant or sample data is here.

- [The map](https://methylation-mvp.github.io/methylation-mvp/) (`index.html`): a zoomable map of
  the tool. The whole system, then each step (what goes in, what happens, what comes out), then
  the real files of made-up requests. Four examples can be followed through it step by step.

The link above opens the page. Clicking the file in the list shows its source instead. The page
is one file and loads nothing from outside.

This is the lean version of the tool. It has no status page: where each request stands is a list
printed in the terminal, shown in the map under "The list". The earlier version, with its status
page sample, is in this repository's history.

The page is generated, not written by hand: the tool's own commands are run on synthetic test
files, and the page is built from that output. Edits belong in the tool, not in this file.
