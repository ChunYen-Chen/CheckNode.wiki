# How to create a bi-directional updated wiki
Reference: https://github.com/marketplace/actions/bi-directional-wiki-sync-action

Original repo:
1. [Optional] If you want the wiki at a different branch, please create a new branch `branch_for_wiki` for the wiki.
1. Copy the `bi-directional-wiki.yaml` to the workflow
1. Add the secret token `TOKEN_FOR_WIKI` to the repo. The access to the token must be set properly.
1. Modify the `bi-directional-wiki.yaml` to match the repo, e.g. `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `token`, and `branch`.

Forked repo:
1. Fork the repo
1. Click the wiki page and create the initial page
1. Create the secret token `TOKEN_FOR_WIKI` in the repo. Note that the name must be the same as the original repo token's name.
1. Edit any file In the `wiki_docs` and push it to `branch_for_wiki`. Now, the wiki on the web should be the same as the code in the repo. * Consider adding a workflow for this step.
1. Now, you may edit the wiki on the web or push the wiki content to the branch_for_wiki. The wiki will be updated for both sides.

## `bi-directional-wiki.yaml`
```YAML
name: Documentation

on:
  push:
    branches:
      - branch_for_wiki
    paths:
      - "wiki_docs/**"
  repository_dispatch:
    types: [wiki_docs]
  gollum:

env:
  GIT_AUTHOR_NAME: Actionbot
  GIT_AUTHOR_EMAIL: actions@github.com

jobs:
  job-sync-docs-to-wiki:
    runs-on: ubuntu-latest
    if: github.event_name != 'gollum'
    steps:
      - name: Checkout Repo
        uses: actions/checkout@v2
      - name: Sync docs to wiki
        uses: newrelic/wiki-sync-action@main
        with:
          source: wiki_docs
          destination: wiki
          token: ${{ secrets.TOKEN_FOR_WIKI }}
          gitAuthorName: ${{ env.GIT_AUTHOR_NAME }}
          gitAuthorEmail: ${{ env.GIT_AUTHOR_EMAIL }}
  
  job-sync-wiki-to-docs:
    runs-on: ubuntu-latest
    if: github.event_name == 'gollum'
    steps:
      - name: Checkout Repo
        uses: actions/checkout@v2
        with:
          token: ${{ secrets.TOKEN_FOR_WIKI }} # allows us to push back to repo
          ref: branch_for_wiki
      - name: Sync Wiki to Docs
        uses: newrelic/wiki-sync-action@main
        with:
          source: wiki
          destination: wiki_docs
          token: ${{ secrets.TOKEN_FOR_WIKI }}
          gitAuthorName: ${{ env.GIT_AUTHOR_NAME }}
          gitAuthorEmail: ${{ env.GIT_AUTHOR_EMAIL }}
          branch: branch_for_wiki
```