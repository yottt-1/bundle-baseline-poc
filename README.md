# bundle-baseline-poc

Minimal reproduction harness for a fork-PR artifact-poisoning issue in a public
GitHub Action that selects its reference artifact by branch name only.

The `.next/` directory here is hand-crafted, not a real Next.js build: the Action
only reads `build-manifest.json`, `react-loadable-manifest.json` and the byte sizes
of the chunk files they list.

This repository exists solely to demonstrate the issue to the Action's maintainers
as part of an authorised vulnerability report. It is not a real application.

<!-- a perfectly ordinary change by a maintainer -->
