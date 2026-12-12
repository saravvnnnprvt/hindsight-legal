# Hindsight — Privacy Policy

_Last updated: 12 December 2026_

Hindsight is an Atlassian Forge app that shows past resolved Jira issues
related to the issue you are viewing.

## Who provides this app

Hindsight is built and maintained by Saravanan, an independent developer.
Contact details are at the end of this page.

## Where the app runs

Hindsight runs entirely on Atlassian's Forge platform, inside Atlassian's
infrastructure. It has no servers of its own and makes no calls to any
third party. No data leaves Atlassian.

## What the app accesses

Hindsight requests two Jira permissions:

- **Read Jira work (`read:jira-work`)** — to search for and read issues in
  the project you are viewing, including their summaries, components,
  labels, status, resolution dates, assignees and remote links.
- **Write Jira work (`write:jira-work`)** — used only by the optional
  "Load sample history" button, which creates clearly labelled sample
  issues for evaluation and demonstration.

## What the app stores

Hindsight stores no personal data in any system of its own, because it has
no systems of its own.

The only data it writes is inside your own Jira site, and only when
you click "Load sample history". That button creates clearly
labelled sample issues, moves them through your project's statuses,
links them to each other, and stores synthetic demonstration values
(sample dates, a sample reopen count and invented names) in a Jira
issue property named `hindsight.meta`. All of it stays in your Jira
site, under your control. Deleting those issues deletes the property
with them.

Hindsight does not use any database, key-value store, object store or
caching layer, and does not send data to any AI or language model.

## Personal data

Hindsight does not copy, export or retain personal data outside Atlassian,
and does not cache data for longer than the lifetime of a single request.
User details such as assignee names are read from Jira and displayed back
to you in the panel; they are never stored by the app.

## Data retention and deletion

Because Hindsight stores nothing outside your Jira site, uninstalling the
app removes its access immediately. Any sample issues it created remain in
your project as ordinary Jira issues until you delete them.

## Changes to this policy

Any changes will be published on this page with an updated date.

## Contact

Questions about this app or this policy can be raised as an issue in this
repository.
