# ios-agent-kit

[![License: MIT](https://img.shields.io/github/license/MacSwarm/ios-agent-kit)](LICENSE)
[![Release](https://img.shields.io/github/v/release/MacSwarm/ios-agent-kit)](https://github.com/MacSwarm/ios-agent-kit/releases)

A skill and two templates that teach Claude Code and Codex to build, test, launch and screenshot iOS apps on a Mac with Xcode. They work on any Mac with Xcode: your own, a CI machine, or a [Macswarm](https://macswarm.com) Pod.

| Path | What it is |
| --- | --- |
| [`skills/ios-build-and-test/SKILL.md`](skills/ios-build-and-test/SKILL.md) | Steps and commands for the agent: find the scheme, pick a Simulator by UDID, build, test with a result bundle, launch, screenshot, report |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Instructions to commit at the root of an iOS repository: scheme, test plan, how to prove a change, how to work next to other agents on one Mac |
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | One line, `@AGENTS.md`, so Claude Code reads the same file as Codex |
| [`examples/agents_api/sandboxes/macos/`](examples/agents_api/sandboxes/macos/) | Application-managed OpenAI Agents API example: run `codex exec-server` on a macOS host and build or test an iOS app through MobileBuildMCP (formerly XcodeBuildMCP) |

The macOS sandbox example matches the version submitted upstream in [openai/openai-cookbook#3468](https://github.com/openai/openai-cookbook/pull/3468).

## Install

```bash
npx skills add macswarm/ios-agent-kit
```

### Claude Code

Add the marketplace, then install the plugin (slash commands inside Claude Code):

```text
/plugin marketplace add MacSwarm/ios-agent-kit
/plugin install ios-agent-kit@macswarm
```

From a shell you can also validate the plugin folder before submitting it to the Claude plugin directory:

```bash
claude plugin validate --strict .
```

Or copy the skill into a repository:

```bash
mkdir -p .claude/skills
cp -R skills/ios-build-and-test .claude/skills/
```

### Codex

Codex loads skills from `.agents/skills` in the repository, or from `~/.agents/skills` for every repository ([Codex docs](https://learn.chatgpt.com/docs/build-skills)).

```bash
mkdir -p .agents/skills
cp -R skills/ios-build-and-test .agents/skills/
```

### Templates

```bash
cp templates/AGENTS.md templates/CLAUDE.md /path/to/your-ios-repo/
```

Fill in the brackets in `AGENTS.md` and commit both files.

## Example prompts

- Build the app for an iOS Simulator, run the unit tests that cover my change, and attach the `xcresult` summary to the PR.
- Launch the app on a booted Simulator, open the onboarding screen I just changed, and attach a screenshot to the pull request.
- The login button crashes on tap. Reproduce it on the Simulator, capture the process log, and open a PR with the failing stack and a screenshot of the screen before the crash.
- After editing the settings UI, build, run the UI tests for that flow, then screenshot each changed screen in the order a user reaches them.

## What the skill expects

- macOS with Xcode and at least one iOS Simulator runtime.
- A repository with an `.xcworkspace`, an `.xcodeproj` or a `Package.swift`.
- Optional: MobileBuildMCP (also published historically as XcodeBuildMCP). If one is connected the agent may use its tools; the evidence it reports is the same.

The skill never installs Xcode, changes signing or erases Simulators. It writes derived data, result bundles and screenshots under `.build/`.

## Running it on Macswarm

Macswarm Pods come with the Latest Xcode, iOS runtimes, pre-booted Simulators, MobileBuildMCP, Claude Code and Codex, and run 2 to 3 agents at once in separate git worktrees. See the quickstarts for [Claude Code](https://macswarm.com/docs/quickstart-claude-code/) and [Codex](https://macswarm.com/docs/quickstart-codex/). The Free plan has 3 Pod-hours. Product site: [macswarm.com](https://macswarm.com).

## Contributing

Issues and pull requests are welcome. Keep commands to what ships with Xcode, and test any change on a Simulator before you open the PR.

## License

[MIT](LICENSE)

Mac, macOS, Xcode, and iOS Simulator are trademarks of Apple Inc. Macswarm is not affiliated with or endorsed by Apple. Claude and Claude Code are trademarks of Anthropic; Codex is a trademark of OpenAI.
