---
name: update-github-info
description: Suggest practical GitHub Info updates from the latest official GitHub Blog and Changelog posts.
intent: Keep Mona's GitHub Info website current with concise, practical developer guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
model-routing: false
model: gpt-6-sol
network:
  allowed:
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    draft: false
    reviewers: [monalisa]
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before making any changes. Fetch https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/. Use only relevant, verifiable information from these sources.

Update `site/content/github-info.md` with concise, practical guidance that helps developers learn GitHub faster. Preserve the existing structure and editorial angle, avoid duplicating current content, and identify each update's source with a direct link to the relevant GitHub Blog, Changelog, or Awesome Copilot workflow. Change no other files.

If the sources cannot be fetched, do not invent or guess. If neither source has a useful, non-duplicate update, make no changes and call `noop` with a brief reason. Otherwise, open one non-draft pull request for Mona (`monalisa`) to review. Summarize the changes and cite their source links in the pull request description; do not write directly to the default branch.
