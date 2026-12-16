---
name: update-github-info
description: Draft website updates for Mona GitHub Info site from official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
tools:
  edit:
  web-fetch:
permissions:
  contents: read
  issues: read
  pull-requests: read
network:
  allowed:
    - defaults
    - github
---

# Update GitHub Info

Read `notes/mona-notes.md` first to understand what Mona cares about for her GitHub Info website.

Use web-fetch to check official GitHub sources, including https://github.blog/ and https://github.blog/changelog/, for updates relevant to Mona notes.

Update `site/content/github-info.md` with relevant official GitHub updates. Keep changes focused, accurate, and cite the official GitHub Blog or GitHub Changelog source for each update.

If there is a meaningful update, create a pull request for Mona to review using safe-outputs. If there is no meaningful update, do not create a pull request.

Always use Mona's notes from notes/mona-notes.md, the GitHub Blog at https://github.blog/, and the GitHub Changelog at https://github.blog/changelog/ when deciding what to update in site/content/github-info.md.
Check https://github.blog/latest/ for the latest GitHub Blog posts.
