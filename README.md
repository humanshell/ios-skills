# iOS Agent Skills

A collection of AI agent skills for iOS and Swift development, aggregated as git submodules. These skills teach AI coding assistants (Claude Code, Codex, Cursor, Gemini, etc.) to write better Swift code targeting iOS 26+ and Swift 6.2+.

All skills are created by [Paul Hudson](https://github.com/twostraws) of [Hacking with Swift](https://www.hackingwithswift.com).


## What's Included

| Submodule | Description | Skill Command |
|-----------|-------------|---------------|
| [SwiftAgents](https://github.com/twostraws/SwiftAgents) | Foundational `AGENTS.md` ruleset for Swift and SwiftUI | N/A (auto-loaded) |
| [Swift-Agent-Skills](https://github.com/twostraws/Swift-Agent-Skills) | Curated directory of community agent skills | N/A (reference only) |
| [SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) | SwiftUI best practices, deprecated API, accessibility, performance | `/swiftui-pro` |
| [SwiftData-Agent-Skill](https://github.com/twostraws/SwiftData-Agent-Skill) | `@Model`, `@Query`, predicates, indexes, migrations, iCloud sync | `/swiftdata-pro` |
| [Swift-Concurrency-Agent-Skill](https://github.com/twostraws/Swift-Concurrency-Agent-Skill) | async/await, actors, Sendable, task groups, structured concurrency | `/swift-concurrency-pro` |
| [Swift-Testing-Agent-Skill](https://github.com/twostraws/Swift-Testing-Agent-Skill) | `@Test`, `#expect`, `#require`, parameterized testing, traits | `/swift-testing-pro` |


## Getting Started

### Clone the repository

```bash
git clone --recurse-submodules https://github.com/<your-username>/ios-skills.git
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

### Install a skill into your project

Each skill can be installed into any AI coding tool that supports the [Agent Skills](https://agentskills.io/home) format:

```bash
npx skills add https://github.com/twostraws/swiftui-agent-skill --skill swiftui-pro
npx skills add https://github.com/twostraws/swiftdata-agent-skill --skill swiftdata-pro
npx skills add https://github.com/twostraws/swift-concurrency-agent-skill --skill swift-concurrency-pro
npx skills add https://github.com/twostraws/swift-testing-agent-skill --skill swift-testing-pro
```

The installer will let you choose whether to install for a single project or globally.

> Requires Node.js. Install with `brew install node` if needed.

### Use the AGENTS.md directly

If you prefer a single rules file over individual skills, copy `SwiftAgents/AGENTS.md` into your project root. AI coding tools will pick it up automatically.


## Using the Skills

### In Claude Code

```
/swiftui-pro
/swiftui-pro Check for deprecated API
```

### In Codex

```
$swiftui-pro
$swiftdata-pro Focus on iCloud sync issues
```

### Natural language

```
Use the Swift Concurrency Pro skill to look for potential concurrency problems in this project.
```

Skills support partial reviews -- specify what you want checked to save tokens and get focused results.


## Keeping Skills Updated

```bash
# Update all submodules to latest upstream
git submodule update --remote --merge

# Update a single submodule
git submodule update --remote --merge SwiftUI-Agent-Skill
```


## Skill Structure

Each skill follows a common layout:

```
skill-name/
  SKILL.md          # Entry point with frontmatter, instructions, and review checklist
  references/       # Granular markdown docs loaded on demand
  agents/           # Platform-specific agent configs (e.g. openai.yaml)
```

The `SKILL.md` defines a review process that loads only the relevant reference files, keeping token usage efficient.


## License

Each submodule has its own license (all MIT). This repository itself is just a convenience wrapper for aggregating them.
