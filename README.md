# Methylation data requests: MVP, on made-up data

Two self-contained pages that show how the lab's data-request tool works. Every person, project,
folder and id in them is invented; no participant or sample data is here.

- [The map](https://methylation-mvp.github.io/methylation-mvp/) (`index.html`): a zoomable map of the tool. The whole system, then each step (what goes in, what
  happens, what comes out), then the real files of made-up requests.
- [The status page](https://methylation-mvp.github.io/methylation-mvp/status-sample.html) (`status-sample.html`): the status page the tool writes, showing where every request stands and
  who must do what next.

The links above open the pages. Clicking a file in the list shows its source instead. Each page
is one file and loads nothing from outside.

Both pages are generated, not written by hand: the tool's own commands are run on synthetic test
files, and the pages are built from that output. Edits belong in the tool, not in these files.
