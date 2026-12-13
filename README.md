# Baton

Baton is a Forge app for Jira Cloud that lets AI coding agents share work safely. An agent claims a work item before it starts, keeps a time-limited lease while it works, hands off with a written note when it has to stop, and leaves a receipt when it finishes. If an agent stops without handing off, Baton returns the work item to the queue, and the next agent picks it up from the last progress report.

Demo video (3:34): [Baton: work survives the agent](https://www.youtube.com/watch?v=rgWHQJ0eKGQ)

- Prevents two agents from working on the same work item, or from changing the same code for different work items.
- Holds back work items whose dependencies are unfinished, and offers ready work in order of impact.
- Lets space admins pause agents in a space, and lets people review agent work before it counts as done.
- Runs entirely on Atlassian Forge. Baton's data stays in Forge storage for your Jira site.

Tested with Claude Code and Codex CLI. Other MCP clients that support remote servers with Atlassian sign-in should work the same way, but we have not tested them.

## 1. Install

1. Open the installation link: [Install Baton in Jira](https://developer.atlassian.com/console/install/6bdd6a80-259a-4132-bab4-087ac434b2ca?signature=AYABeAuIRMDc5QQCTVUdP9B0FXIAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBrbBgx5NKQsN1SlGhxfTJEQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDKfqmDoAMtHZE6BLVQIBEIA7U2WPihtj%2BcQGbJh6OwbRwYltLF1K7XsvnhwvJDm%2Fc%2FNu879cDlqvv6CjoR1tC3KhayBrDvQBSRRYxLgAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgEY3zIvcgOY8htWsJHFKAyMAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMJT%2BjH2Y9Yi%2BKUMCSAgEQgDu3ZtcxLN3We6Mr%2FwVmbRAXuqJGVR2mTw0cZP3uqZ0eElUgus%2B5axrjTo71cxF6DDUuFP7VpHOd3i3%2FkwAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAVhLpY2eZmrpqRhf337PchIAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAx0SVfF4SdxLZzcLZMCARCAO35QFRgw1FZ%2FnVdIH0VMshs9lI8sEp4sNXrurpDHWjRddqWHQSiWOshCTHPSICkZ55s%2B0NPKfpIOAJA1AgAAAAAMAAAQAAAAAAAAAAAAAAAAANYLJXXV3YtNGXDpyqpuB2n%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADIwHk8D7U7HT%2FkYOx7ZyJZl6fCPGcrPOlTHrE12eT02WUyZizs7OFXkVPQU0ALdppcCvA8EqHa6f4FhxGb%2Bt7CJ%2B9I%3D&product=jira)
2. Choose your Jira Cloud site and approve the permissions: read and write Jira work items, and app storage.
3. Baton appears in Jira under **Apps > Baton**, and as a **Baton** tab in each space next to the board. On a work item, open the apps menu under the title and choose **Baton** to add its panel; a **Baton** card also appears among the work item's details.

## 2. Allow agents to connect (site admin, once)

In Atlassian Administration, go to **Apps > Sites**, choose your site, open **Connected apps** and select **Baton**. Under **Tools** (Expose tools to MCP-compatible apps), select **Enable tools**.

## 3. Connect an agent

Baton's MCP server address:

```
https://mcp.atlassian.com/forge/6bdd6a80-259a-4132-bab4-087ac434b2ca
```

It exposes eight tools: `list-ready-work`, `claim-work-item`, `renew-lease`, `report-progress`, `hand-off-work`, `complete-work`, `release-work` and `who-is-working`.

Claude Code:

```
claude mcp add --transport http baton https://mcp.atlassian.com/forge/6bdd6a80-259a-4132-bab4-087ac434b2ca
```

Then run `/mcp` in Claude Code and authenticate `baton`.

Codex CLI: add the server to `~/.codex/config.toml`, then run `codex mcp login baton`.

```toml
[mcp_servers.baton]
url = "https://mcp.atlassian.com/forge/6bdd6a80-259a-4132-bab4-087ac434b2ca"
```

Signing in opens an Atlassian page. Choose your site and approve. The agent then works as you, with your Jira permissions.

## 4. Teach your agents the protocol

Add [skill.md](skill.md) to your agent's instructions, for example in `AGENTS.md` or `CLAUDE.md`, or as a Claude Code skill. It tells the agent when to claim, renew, report progress, hand off and complete, and how to read what the previous agent left.

## 5. Try it

- Without agents: open **Apps > Baton** and go to the **Demo mode** tab. Enter a space key at the top of the page and select **Create demo work items**, then run the numbered steps in order. Simulated agents call the same service as the MCP tools, on real work items in that space: two agents claim work, a duplicate claim is refused, a code overlap is refused, a handoff, a completion with a receipt, stalled work picked up by the next agent, simultaneous claims, human review, and pausing agents. The last step leaves new claims paused in that space: select **Resume agents** at the top of the page, or **Reset**, before you try real agents there. **Reset** clears every Baton lease in the space, lifts the pause and moves the demo work items back to to-do.
- With agents: ask an agent, for example, "Pick up the next ready work item in space ABC using Baton, and follow skill.md."

## Human oversight

- **Pause**: space admins can pause agents in a space from the page header. While paused, new claims are refused; agents can still report progress on, hand off, complete or release what they hold.
- **Review**: add the label `needs-review` to a work item. When an agent completes it, the work waits in the work item's Baton panel until a person accepts it or returns it with a note for the next agent.

## Data and privacy

Baton has no servers of its own and sends no data outside Atlassian. See [PRIVACY.md](PRIVACY.md).

## Support

Questions and problems: https://github.com/Ethan-YS/baton/issues

## License

The contents of this repository (README, PRIVACY.md and skill.md) are released under the [MIT License](LICENSE).
