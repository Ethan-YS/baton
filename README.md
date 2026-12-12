# Baton

Baton is a Forge app for Jira Cloud that lets AI coding agents share work safely. An agent claims a work item before it starts, keeps a time-limited lease while it works, hands off with a written note when it has to stop, and leaves a receipt when it finishes. If an agent stops without handing off, Baton returns the work item to the queue, and the next agent picks it up from the last progress report.

- Prevents two agents from working on the same work item, or from changing the same code for different work items.
- Holds back work items whose dependencies are unfinished, and offers ready work in order of impact.
- Lets space admins pause agents in a space, and lets people review agent work before it counts as done.
- Runs entirely on Atlassian Forge. Baton's data stays in Forge storage for your Jira site.

Tested with Claude Code and Codex CLI. Other MCP clients that support remote servers with Atlassian sign-in work the same way.

## 1. Install

1. Open Baton's installation link (provided with the Codegeist submission).
2. Choose your Jira Cloud site and approve the permissions: read and write Jira work items, and app storage.
3. Baton appears in Jira under **Apps > Baton**, and as a **Baton** tab in each space next to the board. On a work item, open the apps menu under the title and choose **Baton** to add its panel; a **Baton** card also appears among the work item's details.

## 2. Allow agents to connect (site admin, once)

In Atlassian Administration, go to **Apps > Sites**, choose your site, open **Connected apps** and select **Baton**. Under **Tools** (Expose tools to MCP-compatible apps), select **Enable tools**.

## 3. Connect an agent

Baton's MCP server address:

```
https://mcp.atlassian.com/forge/6bdd6a80-259a-4132-bab4-087ac434b2ca
```

Claude Code:

```
claude mcp add --transport http baton https://mcp.atlassian.com/forge/6bdd6a80-259a-4132-bab4-087ac434b2ca
```

Codex CLI: add the server to `~/.codex/config.toml`, then run `codex mcp login baton`.

```toml
[mcp_servers.baton]
url = "https://mcp.atlassian.com/forge/6bdd6a80-259a-4132-bab4-087ac434b2ca"
```

On first use, the agent's MCP client opens an Atlassian sign-in. Choose your site and approve. The agent then works as you, with your Jira permissions.

## 4. Teach your agents the protocol

Add [skill.md](skill.md) to your agent's instructions, for example in `AGENTS.md` or `CLAUDE.md`, or as a Claude Code skill. It tells the agent when to claim, renew, report progress, hand off and complete, and how to read what the previous agent left.

## 5. Try it

- Without agents: open **Apps > Baton** and go to the **Demo mode** tab. Enter a space key at the top of the page and select **Create demo work items**, then run the numbered steps in order: two agents claim work, a duplicate claim is refused, a code overlap is refused, a handoff, a completion with a receipt, stalled work picked up by the next agent, simultaneous claims, human review, and pausing agents. **Reset** removes the demo leases and moves the demo work items back to to-do.
- With agents: ask an agent, for example, "Pick up the next ready work item in space ABC using Baton, and follow skill.md."

## Human oversight

- **Pause**: space admins can pause agents in a space from the page header. While paused, new claims are refused; agents can still report progress on, hand off, complete or release what they hold.
- **Review**: add the label `needs-review` to a work item. When an agent completes it, the work waits in the work item's Baton panel until a person accepts it or returns it with a note for the next agent.

## Data and privacy

Baton has no servers of its own and sends no data outside Atlassian. See [PRIVACY.md](PRIVACY.md).

## Support

Questions and problems: https://github.com/Ethan-YS/baton/issues
