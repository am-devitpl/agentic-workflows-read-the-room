---
name: update-github-info
description: Keep the GitHub Info page current with concise, practical, source-linked updates.
intent: Keep Mona's GitHub Info page useful and current for developers with accurate, source-linked GitHub updates.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[github-info] "'
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
tools:
  bash: false
  cli-proxy: false
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - blog.github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Review items published in the last seven days. Add only new, accurate updates
that help developers learn GitHub faster and fit the page's existing themes.
Review the Awesome Copilot workflows collection as an additional source for
practical GitHub and GitHub Copilot workflow ideas, and cite its relevant
workflows with direct links when used.
Keep summaries short and practical. Cite each update with a direct link to its
source. Preserve the existing page structure and content that remains useful;
do not invent facts or duplicate existing updates.

If either source or the notes cannot be read, or there is no useful new content,
do not change the page; call `noop` with a brief reason. Otherwise edit only
`site/content/github-info.md` and create a non-draft pull request for Mona to
review, summarizing the changes and linking their sources. Never merge the pull
request or write to GitHub directly; use the configured safe output.
