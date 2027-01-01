# How to make a change

All persons can make a change to this repository. The team examines each PR. Then the team accepts or rejects the PR.

## Types of change

### A correction

A correction does not change a rule. These are examples of corrections:

- A word with an error
- A link that does not open the correct page
- A word or a sentence that does not obey STE
- A diagram that does not agree with the text of its section

For a correction, make a PR. A GitHub issue is not necessary for a correction.

### A change to a rule

A change to a rule adds, removes, or changes a rule for the backend. Do these steps:

1. Open a GitHub issue. Tell the team which rule you want to change, and the cause of the change.
2. Wait for the decision of the team in the GitHub issue.
3. If the team accepts the change, make a PR. Write the number of the GitHub issue in the PR.
4. If the team rejects the change, do not make a PR. The team closes the GitHub issue.
5. If the team tells you that it cannot make a decision at this time, make a PR. The PR adds the item to [Items without a decision](docs/18-open-items.md). Write the number of the GitHub issue in the PR.
6. An item stays in [Items without a decision](docs/18-open-items.md) until the team makes a decision. Then make a PR that removes the item from that page. If the team accepted the change, make the change in the same PR.

### A change to the instructions

Some files give instructions and are not pages of the rules. Examples are `CONTRIBUTING.md`, `README.md`, and the PR template. A change to these instructions is not a change to a rule for the backend. For this type of change, make a PR. Tell the team the cause of the change in the PR. A GitHub issue is not necessary.

## Rules for the pages

When you change a page, obey these rules:

- Write all text in ASD-STE100 Simplified Technical English. Refer to [Write in STE](#write-in-ste).
- Keep one page for each section. The title of a page starts with the number of its section, for example `# 7. Concurrency and the sequence of writes`.
- The file name of a page starts with the number of its section, for example `07-concurrency.md`. Section 4 is different: its pages are in the `docs/04-layers` folder. In that folder, `README.md` is section 4, and `01-data-sources.md` to `06-key-value-store.md` are sections 4.1 to 4.6.
- If you add, remove, or move a page, change `docs/README.md` and all the links to the page. For a page of section 4, also change the list in `docs/04-layers/README.md`.
- Do not change a rule without a review. Add an item that does not have a decision to `docs/18-open-items.md`.
- Each diagram is an `.svg` file in the `docs/diagrams` folder. The `<style>` section of each file has two sets of colors. The second set is for dark mode. Keep the two sets.
- Each shape and each `<text>` of a diagram must get its colors from a `class` in the `<style>` section. Do not put a `fill` or `stroke` color on a shape or a `<text>`. That color does not change in dark mode.
- The title of a diagram is in three locations. Keep the same title in the three locations:
  - The `<title>` of the `.svg` file
  - The first `<text>` of the `.svg` file
  - The alternative text of the image in the page

## Write in STE

All the text of this repository is in ASD-STE100 Simplified Technical English (STE). STE has rules and a dictionary of approved words. Each word has one meaning, and each sentence is short. Thus, a person who knows only some English can read the text. You can get the STE standard from [ASD](https://www.asd-ste100.org).

### Install the STE checker

The team recommends the `writing-ste` plugin for Claude Code. Its checker finds many STE errors before the review. You must have these items:

- macOS. The plugin uses macOS to read the PDF file.
- Python 3.9 or a higher version.
- Claude Code 2.1.316 or a higher version.
- The ASD-STE100 PDF file.

1. Get the ASD-STE100 PDF file from [ASD](https://www.asd-ste100.org).
2. Type this command in a Claude Code session:

   ```text
   /plugin install writing-ste --marketplace rexcosta/claude-kit
   ```

3. Make the dictionary file from the PDF file. Refer to the [instructions of the plugin](https://github.com/rexcosta/claude-kit/tree/main/plugins/writing-ste).
4. To do the STE check of a file, write `Do the STE check of FILE` in a Claude Code session.
5. To do the STE check of a text, write `Do the STE check of this text` in a Claude Code session. Then write the text.

NOTE: The checker does not know the technical nouns of this repository, for example "facade", "paginator", and "use case". It shows an error for each of these words. These errors are not a problem. The plugin can add these words to your word list.

NOTE: The checker examines only Markdown text. It does not examine the alternative text of an image, and it cannot examine an `.svg` file.

For a diagram, do step 5 with the text of each `<title>` and each `<text>` of the `.svg` file. Also do step 5 with the alternative text of the image.

If you cannot do the STE check, write the text in STE without the checker. Tell the reviewer about this in the PR. Then the reviewer does the STE check.

## Make a PR

1. If you do not have permission to change this repository, make a copy of it in your GitHub account. On GitHub, the name of this copy is "fork". To make it, select "Fork" on the page of this repository.
2. Make a branch from `main`. If you made a copy, make the branch in your copy.
3. Make the change. Obey the [rules for the pages](#rules-for-the-pages).
4. Do the STE check.
5. Make a PR. If you make the PR in a browser, GitHub puts the PR template in the text of the PR. If you use a different tool, put the text of `.github/pull_request_template.md` in the PR. Write the information in each part of the template.
6. The team examines the PR. If the team wants changes, make the changes in the same branch.

## License

This repository uses the MIT license. Refer to [LICENSE](LICENSE). When you make a PR, your change also uses the MIT license.
