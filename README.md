# designing-data-intensive-apps

> A Claude Code skill: chapter-by-chapter knowledge base of Martin Kleppmann's *Designing Data-Intensive Applications*.

Ask about `write skew`, `quorums`, or `event sourcing` while you're designing a system, and your agent answers from Kleppmann's frameworks — replication, partitioning, transactions and isolation levels, consistency and consensus, batch and stream processing, storage engines, data integration.

## Install (Claude Code)

```
/plugin marketplace add theabecaster/claude-plugins
/plugin install designing-data-intensive-apps@abe-plugins
```

## Install (any other agent harness)

Plain Markdown with YAML frontmatter — no code, no dependencies. Clone and copy the skill directory wherever your harness looks for skills:

```sh
git clone https://github.com/theabecaster/designing-data-intensive-apps.git
cp -R designing-data-intensive-apps/skills/designing-data-intensive-apps ~/.claude/skills/
```

| Harness | Path |
| --- | --- |
| Claude Code (user) | `~/.claude/skills/<name>/` |
| Claude Code (project) | `<repo>/.claude/skills/<name>/` |
| Amp / generic | `~/.agents/skills/<name>/` |
| GitHub Copilot CLI | `~/.copilot/skills/<name>/` |

Or just point any agent at `SKILL.md` and let it read `chapters/` on demand.

## Usage

- **No argument** — loads the core frameworks and topic index.
- **A topic** — `write skew`, `quorums`, `event sourcing`; the agent reads the relevant chapter first.
- **A chapter** — `ch07` loads that chapter in full.

## Layout

```
SKILL.md          entry point: core frameworks, topic index
cheatsheet.md     fast lookup
patterns.md       recurring design patterns
glossary.md       terms
chapters/         ch01–ch12, loaded on demand
```

Progressive disclosure — `SKILL.md` is what stays in context; chapter files load only when the topic calls for them.

## Attribution

Original study notes — summary, paraphrase, and brief quotation — of *Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly Media, 2017). This is not the book, is not affiliated with or endorsed by the author or publisher, and is no substitute for reading it. All underlying ideas and any quoted phrasing belong to Kleppmann. [Buy the book.](https://dataintensive.net/)

Packaging (plugin manifest, README) is MIT.
