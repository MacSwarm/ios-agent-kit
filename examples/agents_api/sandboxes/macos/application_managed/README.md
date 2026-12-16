# Application-managed macOS sandbox

The application creates an Agents API session with a `self_hosted`
environment, starts `codex exec-server` on this Mac, attaches MobileBuildMCP
as an environment stdio MCP tool, and asks the agent to inspect, build, or
test an iOS project under `WORKSPACE`.

This mirrors the structure of OpenAI's cookbook sandbox examples under
[`examples/agents_api/sandboxes`](https://github.com/openai/openai-cookbook/tree/main/examples/agents_api/sandboxes).

## Prerequisites

Install and configure these on the Mac that will run the executor:

- macOS with Xcode and at least one iOS Simulator runtime
- Node.js 18 or later (for `npx`)
- Codex CLI (`npm install -g @openai/codex`, or the installers in the
  [Codex README](https://github.com/openai/codex))
- MobileBuildMCP reachable as `npx -y mobilebuildmcp@2.7.1 mcp`
  ([MCP clients](https://github.com/getsentry/xcodebuildmcp.com/blob/main/app/docs/_content/clients.mdx);
  the npm package `xcodebuildmcp` still exists and points at the same
  product line)
- An iOS project (`.xcworkspace`, `.xcodeproj`, or `Package.swift`) checked
  out under `WORKSPACE`
- `OPENAI_API_KEY` for application requests (`api.agents.read`,
  `api.agents.write`, and `api.responses.write` as described in the
  [self-hosted sandboxes](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted)
  guide)
- A separate restricted `OPENAI_EXECUTOR_API_KEY` (environment key) passed
  into the executor as `CODEX_API_KEY`. Both keys must share the same owner,
  organization, and project.

Any Mac works. Hosted Macs are also available at
[https://macswarm.com](https://macswarm.com).

## Run

From this repository root, on the Mac:

```bash
export OPENAI_API_KEY=...
export OPENAI_EXECUTOR_API_KEY=...
export WORKSPACE=/absolute/path/to/your-ios-repo
uv run examples/agents_api/sandboxes/macos/application_managed/main.py
```

Optional environment variables:

| Variable | Default | Meaning |
| --- | --- | --- |
| `WORKSPACE` | current working directory | Absolute path the session uses as `workspace_directory` |
| `IOS_SCHEME` | (empty) | Scheme name mentioned in the agent prompt when set |
| `AGENT_MODEL` | `gpt-5.6-sol` | Model id for the session agent (same default as the cookbook E2B example) |
| `MOBILEBUILDMCP_PACKAGE` | `mobilebuildmcp@2.7.1` | Exact npm package pin started over stdio |

The script starts `codex exec-server --remote <remote_url> --environment-id <id>`
as a local subprocess, streams one turn, then stops the executor and deletes
the session.

## Not tested here

This environment has no Mac, no Xcode, and no OpenAI Agents API credentials.
The commands and fields below were checked against OpenAI docs, the Codex CLI
help for `exec-server`, the cookbook sandbox examples, and MobileBuildMCP
client docs. End-to-end execution on hardware was not run.

## References

- [Self-hosted sandboxes](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted)
- [MCP connections](https://developers.openai.com/api/docs/guides/agents-api/tools/mcp)
- [OpenAI cookbook sandboxes](https://github.com/openai/openai-cookbook/tree/main/examples/agents_api/sandboxes)
- [MobileBuildMCP / XcodeBuildMCP clients](https://github.com/getsentry/xcodebuildmcp.com/blob/main/app/docs/_content/clients.mdx)
