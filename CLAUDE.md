# Instructions for Claude Code

This repository contains the rules for the backend of an app. The rules are Markdown pages in the `docs` folder.

- Write all text in ASD-STE100 Simplified Technical English. Use the `writing-ste` skill.
- Keep one page for each section. The title of a page starts with the number of its section, for example `# 7. Concurrency and the sequence of writes`.
- The file name of a page starts with the number of its section, for example `07-concurrency.md`. Section 4 is different: its pages are in the `docs/04-layers` folder. In that folder, `README.md` is section 4, and `01-data-sources.md` to `06-key-value-store.md` are sections 4.1 to 4.6.
- If you add, remove, or move a page, change `docs/README.md` and all the links to the page. For a page of section 4, also change the list in `docs/04-layers/README.md`.
- Do not change a rule without a review. Add an item that does not have a decision to `docs/18-open-items.md`.
- Each diagram is an `.svg` file in the `docs/diagrams` folder. The `<style>` section of each file has two sets of colors. The second set is for dark mode. Keep the two sets.
- Each shape and each `<text>` of a diagram must get its colors from a `class` in the `<style>` section. Do not put a `fill` or `stroke` color on a shape or a `<text>`. That color does not change in dark mode.
