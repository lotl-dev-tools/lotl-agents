# LOTL agent skills

LOTL skills work with the scanned project you are viewing in LOTL Desktop. The desktop
checks your project’s **Allow agent access** policy and talks to the hosted API
using its own signed-in session. Existing manual MCP tokens still work.

## Connect a coding agent on Linux

Install the CLI for Codex, Claude Code or OpenCode and set up its account as usual.
Open LOTL Desktop and select **Connect** for that client on the home screen or
in **Settings → Agents**. You can connect several clients independently.
**Check again** refreshes detection. Desktop never installs the agent itself.

Each connection adds the six skills and registers `lotl` in the agent's user
configuration. The shared connector lives in `$XDG_DATA_HOME/lotl/bin/lotl-mcp`
(normally `~/.local/share/lotl/bin/lotl-mcp`). AppImage users can move or replace
the image after setup. Keep Desktop open in the same Linux user session.

| Client | Default personal skills | User configuration |
| --- | --- | --- |
| Codex | `~/.agents/skills` | `~/.codex/config.toml` |
| Claude Code | `~/.claude/skills` | `~/.claude.json` and `~/.claude/settings.json` |
| OpenCode | `~/.config/opencode/skills` | `~/.config/opencode/opencode.json` or `opencode.jsonc` |

**Automatically approve sketch publishing** starts checked for new connections.
It covers the `lotl_submit_sketch` tool, including walkthroughs, across agent-enabled
projects. Clear it to request review through the client. Other agent policies can
still require approval or prevent a submission. Catalogue permissions are unchanged.

After an upgrade use **Update setup** to refresh the connector and bundled skills.
Existing Desktop launcher registrations in Codex can migrate through **Connect Codex**.
Setup stops on conflicting servers or customized skills. You can change the approval
setting separately with **Save changes**. Restart the agent session after changes.
**Disconnect** removes the registration and its sketch rule. Close existing sessions
to end their access. Installed skills and the shared connector stay on disk.

## Manual Codex setup

From a checkout you intend to keep:

```sh
mkdir -p "$HOME/.agents/skills"
for skill in lotl-sketch lotl-detailed-sketch lotl-proposal lotl-walkthrough lotl-review lotl-catalogue; do
    ln -sT "$PWD/skills/$skill" "$HOME/.agents/skills/$skill"
done
codex mcp add lotl --env "XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR" -- lotl-desktop --agent-stdio
```

Use the full path to the LOTL launcher in place of `lotl-desktop` if it is not
on your PATH. If a Codex MCP server named `lotl` already exists, check what it
points to before replacing it. This version communicates only within the same
Linux user session; it is not a remote MCP URL.

Open a scanned project in LOTL Desktop with its local checkout attached and
enable agent access there or via the desktop default. Start a new client session.
Use `$lotl-sketch` in Codex, `/lotl-sketch` in Claude Code, or ask OpenCode to
use the `lotl-sketch` skill. The same names work for the other operations.

| Codex invocation | Result |
| --- | --- |
| `$lotl-sketch` | Publish one file-level plan. |
| `$lotl-detailed-sketch` | Expand a plan with proposed functions, types, and relationships. |
| `$lotl-proposal` | Publish competing file-level plans for the same feature. |
| `$lotl-walkthrough` | Publish an ordered walkthrough of a flow or proposal. |
| `$lotl-review` | Review the current architecture and publish anchored findings. |
| `$lotl-catalogue` | Review every call initially, then all unmatched calls. Verify reusable API returns and operation decisions. |

Open **Sketches → Refresh** in LOTL to see the published result.
Review catalogue results in **Settings → Catalogues**. This uses the same connector and project permission. If you
installed an older copy of the skill, update the skill folder including its references and start a new agent session.
LOTL preserves locally modified skills.
Only the owner can import user-wide rules in the app. The agent can read those
rules in the current project context, but cannot write or enable them.

The connection binds to the open project on its first tool call. To work on a
different project, open it in LOTL and start a fresh MCP session. Turning agent
access off blocks subsequent calls immediately; it cannot undo a submission
already sent to the server.

See the official [Codex MCP guide](https://developers.openai.com/codex/mcp)
and [skills guide](https://developers.openai.com/codex/skills) for the CLI and
skill locations. To uninstall, remove the skill links or folders and use
`codex mcp remove lotl` if that entry is no longer needed.
