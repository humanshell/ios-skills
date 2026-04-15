# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a collection of git submodules aggregating Paul Hudson's (twostraws) iOS/Swift AI agent skills and reference material. It is not a buildable Swift project itself -- it is a knowledge base for AI coding assistants targeting iOS 26+ and Swift 6.2+.

## Submodule Layout

- **SwiftAgents/** -- An `AGENTS.md` file with comprehensive Swift/SwiftUI coding rules. This is the foundational ruleset that the skill submodules build upon.
- **Swift-Agent-Skills/** -- A curated directory (links + metadata) of community-maintained agent skills for Apple platform development. No executable code.
- **SwiftUI-Agent-Skill/** -- "SwiftUI Pro" skill. Skill entry point: `swiftui-pro/SKILL.md`. Reference docs in `swiftui-pro/references/` cover API deprecations, views, data flow, navigation, design, accessibility, performance, Swift conventions, and hygiene.
- **SwiftData-Agent-Skill/** -- "SwiftData Pro" skill. Entry point: `swiftdata-pro/SKILL.md`. Covers `@Model`, `@Query`, predicates, indexes, migrations, relationships, iCloud sync.
- **Swift-Concurrency-Agent-Skill/** -- "Swift Concurrency Pro" skill. Entry point: `swift-concurrency-pro/SKILL.md`. Covers async/await, actors, Sendable, task groups, `@concurrent`, structured concurrency.
- **Swift-Testing-Agent-Skill/** -- "Swift Testing Pro" skill. Entry point: `swift-testing-pro/SKILL.md`. Covers `@Test`, `#expect`, `#require`, parameterized testing, traits, exit tests, confirmations.

## How the Skills Work

Each skill submodule follows the [Agent Skills](https://agentskills.io/home) format:

1. **SKILL.md** -- Frontmatter (name, description, license, metadata) plus instructions and a review process checklist.
2. **references/** -- Granular markdown files the skill loads on demand (e.g. `references/api.md`, `references/performance.md`). Skills load only relevant reference files for partial reviews to save tokens.
3. **agents/** -- Platform-specific agent configs (e.g. `openai.yaml`).

Skills are invoked via `/swiftui-pro`, `/swiftdata-pro`, `/swift-concurrency-pro`, `/swift-testing-pro` in Claude Code (or `$skill-name` in Codex). They can also be installed into projects via `npx skills add <repo-url> --skill <skill-name>`.

## Key Conventions (from SwiftAgents/AGENTS.md)

When working on Swift/SwiftUI code in conjunction with these skills:

- Target **iOS 26+**, **Swift 6.2+** with strict concurrency
- Use `@Observable` (not `ObservableObject`/`@Published`/`@StateObject`), mark `@MainActor` unless project uses Main Actor default isolation
- Use `NavigationStack` (not `NavigationView`), `foregroundStyle()` (not `foregroundColor()`), `clipShape(.rect(cornerRadius:))` (not `cornerRadius()`)
- Use modern `FormatStyle` API (not legacy `DateFormatter`/`NumberFormatter`)
- Use `async`/`await` over closures; never use GCD (`DispatchQueue.main.async`)
- SwiftData with CloudKit: no `@Attribute(.unique)`, all properties need defaults or optionals, all relationships optional
- Prefer Xcode MCP tools (`BuildProject`, `DocumentationSearch`, `RenderPreview`, etc.) over generic alternatives when available

## Submodule Management

```bash
# Clone with all submodules
git clone --recurse-submodules <this-repo-url>

# Update all submodules to latest upstream
git submodule update --remote --merge

# Update a single submodule
git submodule update --remote --merge SwiftUI-Agent-Skill
```
