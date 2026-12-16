# macOS host sandbox

Run an OpenAI Agents API session against a self-hosted environment on a
macOS machine (for example a Mac mini you own). The application creates the
session, starts `codex exec-server` on the Mac, and asks the agent to build
or test an iOS app through MobileBuildMCP (the current package name for what
was previously published as XcodeBuildMCP).

| Mode | Entry point |
| --- | --- |
| Application-managed | [`application_managed/README.md`](application_managed/README.md) |

Webhook-managed provisioning is not included here. See OpenAI's
[sandbox lifecycle](https://developers.openai.com/api/docs/guides/agents-api/environments/lifecycle)
guide if you need that mode.

Any Mac with Xcode works. Hosted Macs are also available at
[https://macswarm.com](https://macswarm.com).
