# LOTL agent skills

LOTL skills work with the scanned project you are viewing in LOTL Desktop. The desktop
checks your project’s **Allow agent access** policy and talks to the hosted API
using its own signed-in session. Existing manual MCP tokens still work.

## Set up Codex on Linux

You need a LOTL Desktop build with `--agent-stdio` and a hosted beta that
supports the desktop connection. Neither a skill install nor local setup
grants a beta account.

On a compatible installed desktop package, choose **Connect Codex** when LOTL
first opens, or go to **Settings → Desktop → Agent setup**. This installs the bundled
skills and registers the connector. Project access is controlled in LOTL Desktop.
Setup preserves customized skills and existing connector configurations.

For manual setup, from a checkout you intend to keep:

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
enable agent access there or via the desktop default. Start a new Codex session
and invoke a skill by name.

| Codex invocation | Result |
| --- | --- |
| `$lotl-sketch` | Publish one file-level plan. |
| `$lotl-detailed-sketch` | Expand a plan with proposed functions, types, and relationships. |
| `$lotl-proposal` | Publish competing file-level plans for the same feature. |
| `$lotl-walkthrough` | Publish an ordered walkthrough of a flow or proposal. |
| `$lotl-review` | Review the current architecture and publish anchored findings. |
| `$lotl-catalogue` | Create or update the project semantic catalogue and verify the result. |

Open **Sketches → Refresh** in LOTL to see the published result.
Review catalogue results in **Settings →
Catalogues**, or use **System → Catalogue setup → Check setup** to load the
latest analysis. This uses the same connector and project permission. If you
installed an older copy of the skill, update that `SKILL.md` from this repo
and start a new agent session; LOTL will not overwrite a modified skill.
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
