# Zensical Migration TODO

Tracked here per the Zensical migration conversion-plan.md / fleet-rollout-status.md
process in `dmccreary/zensical-test`. This file is auto-excluded from the
build via the `**/TODO.md` entry in `exclude_docs:`.

## Known, non-blocking feature loss under Zensical

- **`mkdocs-glightbox` (click-to-enlarge image lightbox) is silently dropped
  by Zensical.** Zensical ignores all third-party MkDocs plugins (only
  `search` is built in) -- confirmed empirically: `mkdocs build` emits
  `assets/javascripts/glightbox.min.js` and `assets/stylesheets/glightbox.min.css`,
  `zensical build` emits neither. The build is clean either way (no error,
  no warning), so this is easy to miss. Effect: images that were
  click-to-enlarge under MkDocs just open as plain static images under
  Zensical -- a real but minor feature loss, not a broken page. Per the
  rollout's standing call on this class of regression (same treatment as
  `mkdocs-network-graph-plugin` and `glightbox` losses in other migrated
  repos), this is **not a blocker** and is not being chased with a
  Zensical-side workaround here -- flagging only.
