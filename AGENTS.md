# AGENTS.md

Guidance for AI coding agents (and the humans driving them) contributing to `@mdn/browser-compat-data`.

Reviewers are a few maintainers with limited time, and a PR is a conversation between two humans. Each rule below exists to save their time: a short PR with checkable evidence gets merged faster than a long one. The human author is responsible for every line of the PR and must be able to answer review questions about it in their own words.

## Where to look

- `docs/contributing.md`: workflow, and how to find evidence (mdn-bcd-collector, browser source, vendor trackers).
- `docs/data-guidelines/`: notes style, partial implementations, and other data rules.
- `schemas/compat-data-schema.md`: version values, including ranged (`≤`) values.

## Attribution

- Do not add `Co-Authored-By` trailers for models or tools. `Co-Authored-By` is for humans.
- Do not add session or share links (e.g. `Claude-Session: https://...`) to commits or PR text. Reviewers cannot open them.
- Disclose LLM use in the first line of the Summary section, naming the tool and what it produced, e.g. "LLM-assisted (<tool and model>): data and description." Do not add a claim that it was checked; the evidence section shows that.

## Evidence

- Every changed value must be backed by evidence you cite. If you cannot cite evidence for a claim behind a data change, do not make that change. Removing the claim from the description is not enough. Open an issue with the lead instead.
- Evidence must be checkable by the reviewer: a link to the exact commit, bug, spec section, or release note, or a test case URL with browser, version, and result. Avoid the word "verified"; say what was tested or read.
- If an agent gathered the evidence, the human author opens every link and confirms it says what the description claims.
- Do not infer a version from a sibling feature or a release date. Find the commit, bug, or release note, or test it. Use a ranged value (`≤`) only as `schemas/compat-data-schema.md` allows: support is confirmed in that version and an earlier boundary is impractical to find.
- Do not use existing BCD data as evidence for a new value (e.g. copying a sibling feature's version). If existing data looks wrong, open an issue or a separate PR.
- Use `mirror` for derivative browsers (Chrome Android, Firefox Android, WebView, Opera, etc.) unless you have evidence of a difference. Do not set their values from a guess.

## PR title and description

- Title: describe the change, e.g. "Chrome 49 adds `Proxy.revocable`". Data PRs use plain titles. Tooling, CI, schema, and test PRs use conventional-commit prefixes. PRs are squash-merged, so the title becomes the commit.
- Keep every section of `.github/PULL_REQUEST_TEMPLATE.md`.
- Summary: one or two sentences on what changes. Do not restate the diff, list changed files, or describe each JSON field.
- Test results and supporting details: only evidence a reviewer cannot get from the diff. Prefer a small table (browser, version, result) plus links.
- Link long output (a gist or test page) instead of pasting it. Do not paste LLM research transcripts, collapsed or not.
- Do not report that `npm test`, `npm run lint`, or formatting passed. Pre-commit hooks and CI run these. "Test results" means tests in browsers or runtimes, or collector results.
- If you did not check a browser or version, say so in one line and do not change its data.
- Do not paste unrelated background or alternative approaches.

## Scope of the change

- One aspect per PR.
- Only change data the task requires. Do not touch existing notes outside the task.
- Add a note only where `docs/data-guidelines/` calls for one (e.g. `partial_implementation`, OS limitations) or where the support statement would mislead without it. Keep it to one or two sentences ending in a source link, using the link text `bug 123` and the short URL form the linter enforces. Do not restate MDN documentation in notes.
- Search open and closed PRs and issues for the same feature before opening a PR, to avoid duplicates.
- If you are new to this repo, open one PR and wait for review feedback before opening more, and keep at most three open. This lets you apply feedback from earlier PRs to later ones.

## Issues and comments

- Label LLM-generated research in its first line, and include the links that back each claim.
- Do not answer a review question by pasting LLM output. Answer in your own words, or say you do not know.
- Do not ask maintainers to test a claim your tool made. Test it, or file it as an issue.
