# Agent Skills

A collection of agent skills that extend capabilities across planning, development, and tooling.

## Development

These skills help you write, refactor, and fix code.

- **aha** — Discuss whether a specific piece of code is better as a separate function/variable or inlined — steelmanning the abstraction before any verdict, never reflexively unwrapping. Named for "Avoid Hasty Abstractions."

```sh
npx skills@latest add mesqueeb/skills/aha
```

- **close-the-loop** — Review and close GitHub tickets, PRs, or local task files by verifying implementation, tests, and documentation.

```sh
npx skills@latest add mesqueeb/skills/close-the-loop
```

- **mop-the-slop** — Mop up code "slop" (sloppy comments, dead code, off-convention idioms, untidy tests, spec drift) by reviewing a target set of code (PR, working tree, staged, agent output, or conversation context) through independent "lenses" — one read-only sub-agent each — and applying the fixes autonomously.

```sh
npx skills@latest add mesqueeb/skills/mop-the-slop
```

- **read-terminal** — Read the scrollback of another iTerm2 tab (a dev server, watcher, build) so the agent can check logs of processes you're running yourself. macOS + iTerm2 only.

```sh
npx skills@latest add mesqueeb/skills/read-terminal
```

- **swift-prototype-visual-choice-gallery** — Compare SwiftUI proposals using native rendered screenshots in an HTML gallery with selectable alternatives and feedback export.

```sh
npx skills@latest add mesqueeb/skills/swift-prototype-visual-choice-gallery
```

## Documentation

- **apple-documentation** — Research Apple APIs, HIG, Swift, WWDC sessions, sample code, and Swift-DocC through the Cupertino and Sosumi CLIs.

```sh
npx skills@latest add mesqueeb/skills/apple-documentation
```

## Other Skills

Other skills I use:

```sh
# Planning & Design
  # - **grill-me** — Get relentlessly interviewed about a plan or design until every branch of the decision tree is resolved.
npx skills@latest add mattpocock/skills/grill-me
  # - **to-prd** — Create a PRD through an interactive interview, codebase exploration, and module design. Filed as a GitHub issue.
npx skills@latest add mattpocock/skills/to-prd
  # - **to-issues** — Break a PRD into independently-grabbable GitHub issues using vertical slices.
npx skills@latest add mattpocock/skills/to-issues
  # - **request-refactor-plan** — Create a detailed refactor plan with tiny commits via user interview, then file it as a GitHub issue.
npx skills@latest add mattpocock/skills/request-refactor-plan

# Development
  # - **tdd** — Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
npx skills@latest add mattpocock/skills/tdd
  # - **triage-issue** — Investigate a bug by exploring the codebase, identify the root cause, and file a GitHub issue with a TDD-based fix plan.
npx skills@latest add mattpocock/skills/triage-issue
  # - **improve-codebase-architecture** — Explore a codebase for architectural improvement opportunities, focusing on deepening shallow modules and improving testability.
npx skills@latest add mattpocock/skills/improve-codebase-architecture

# Tooling & Setup
  # - **git-guardrails-claude-code** — Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, etc.) before they execute.
npx skills@latest add mattpocock/skills/git-guardrails-claude-code

# Writing & Knowledge
  # - **write-a-skill** — Create new skills with proper structure, progressive disclosure, and bundled resources.
npx skills@latest add mattpocock/skills/write-a-skill
  # - **ubiquitous-language** — Extract a DDD-style ubiquitous language glossary from the current conversation.
npx skills@latest add mattpocock/skills/ubiquitous-language
```
