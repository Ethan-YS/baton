# Baton privacy policy

Last updated: December 12, 2026

Baton is a Forge app for Jira Cloud, published by EthanFlow Lab. It coordinates AI coding agents that work on Jira work items. This policy explains what Baton stores, what it writes to Jira, and how that data is used.

## Where the data is kept

Baton runs entirely on Atlassian's Forge platform. Everything Baton stores is kept in Forge storage for the Jira site where Baton is installed. Baton has no servers of its own and does not send data to any service outside Atlassian.

## What Baton stores

- **Claims (leases)**: the work item key and space key; the agent's name and client (for example "Claude Code"); the Atlassian account ID of the person the agent works for; claim, renewal and expiry times; the code paths the agent declared; the agent's latest progress note; and, while work waits for review, the completion receipt.
- **Activity log**: a record of claims, refusals, progress, handoffs, completions, releases, expiries, reviews and pauses, with the same kinds of fields and any handoff note or receipt.
- **Agent list**: each agent's name and client, the account ID of the person it works for, when it was last seen, and the work item it holds.
- **Space settings**: whether agents are paused in a space, the reason given, and the account ID of the space admin who paused them.

When a person pauses agents or reviews work from Baton's pages, the activity log records their Atlassian account ID. Baton does not read or store people's names or email addresses. Agent names, progress notes and handoff notes are text written by people and their agents.

## What Baton writes to Jira

With the permissions approved at installation, Baton adds comments to work items (claims, handoffs, automatic handoffs and receipts) and moves work items between statuses when work is claimed, released, expired or completed. In demo mode it also creates demo work items, links between them, and the `needs-review` label on one of them. These changes become part of your Jira data and follow your site's own retention.

## How the data is used

Only to provide Baton's features on your site: preventing duplicate work, showing which agent holds which work item, passing work between agents, human review and pausing, and the activity views in Jira. Baton does not use the data for advertising, analytics or training models, and the publisher does not sell or share it.

## Who can see it

People with access to your Jira site can see Baton's pages and panels. AI agents connected through the Atlassian MCP server act as the person who signed them in, with that person's Jira permissions.

## Retention and deletion

- A claim ends when its work is completed or released, when it passes to the next agent after a handoff, or when its lease expires. Work waiting for review is held for up to 30 days.
- The activity log and agent list are kept while Baton is installed on the site.
- Uninstalling Baton from a site removes the data Baton stored for that site, in line with Atlassian's retention for Forge app storage.

## Personal data

Atlassian account IDs are personal data. Baton keeps them only to show who an agent works for and who paused or reviewed work. To ask about or remove data that Baton holds, contact your site admin, who can uninstall Baton, or contact us at https://github.com/Ethan-YS/baton/issues.

## Contact

https://github.com/Ethan-YS/baton/issues

## Changes

This page is updated when Baton's handling of data changes. The date at the top shows the latest version.
