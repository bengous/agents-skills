# agents-skills

Reusable agent workflows for writing, architecture, development, and repo
maintenance.

## Quick Start

Install every skill:

```bash
npx skills add bengous/agents-skills
```

Install one skill:

```bash
npx skills add bengous/agents-skills --skill state-machine
```

Some skills need extra local setup. Notably, [`goalify`](goalify/README.md) uses
the `codex-goal` helper to write protected long goal files under
`.agents/goals/`.

The installer commands use the [skills.sh](https://skills.sh/) CLI.

## Start Here

Useful entry points:

- [`goalify`](goalify/) converts rough intent into a compact Codex `/goal`
  payload or protected `.agents/goals` file.
- [`looper`](looper/) designs dynamic Codex loops, including PR feedback loops,
  stacked PR loops, maintenance loops, and loop-to-`/goal` payloads.
- [`intent-to-workflow`](intent-to-workflow/) turns a broad intention into local
  planning artifacts with human gates.

## Local Development

Prepare the Rust toolchain and repo validation tools:

```bash
./install.sh
```

Validate all skill frontmatter:

```bash
cargo run -p skills-tools -- validate frontmatter
```

Validate one skill:

```bash
cargo run -p skills-tools -- validate frontmatter state-machine/SKILL.md
```

Run the full Rust quality gate:

```bash
scripts/check-rust.sh
```

If the Rust dependency tools are missing, install them with:

```bash
cargo install cargo-deny cargo-machete --locked
```

The Rust workspace uses strict formatting, linting, dependency, license, and
unused-dependency checks. See `rustfmt.toml`, `clippy.toml`, `Cargo.toml`,
`deny.toml`, and `scripts/check-rust.sh`.

## Naming

- No suffix: general skill or repo workflow.
- `-cc` suffix: Claude Code specific or optimized.

## Skills

### General

| Skill                                                           | Description                                                                                                                   |
| --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| [`batch-update`](batch-update/)                                 | Update repo dependencies and tooling in researched, validated, committed batches                                              |
| [`goalify`](goalify/)                                           | Convert rough intent into a compact Codex `/goal` payload or protected `.agents/goals` file                                   |
| [`humanizer`](humanizer/)                                       | Remove signs of AI-generated writing from text                                                                                |
| [`intent-to-workflow`](intent-to-workflow/)                     | Human-gated planner that turns explicit intent into local workflow artifacts                                                  |
| [`looper`](looper/)                                             | Design, audit, and convert rough work into dynamic Codex loops with gates, validation, and stop/pause conditions              |
| [`of`](of/)                                                     | Open an explicit or recently mentioned local file in the default viewer                                                       |
| [`premium-handoff`](premium-handoff/)                           | Turn selected targets into compact handoffs for scarce premium models                                                        |
| [`promptify`](promptify/)                                       | Transform rough dictated intent into a compact GPT-5.5-optimized prompt                                                       |
| [`room-plan`](room-plan/)                                       | Draw a printable line plan of a room from its measurements and compute its paint areas                                        |
| [`slice-runner`](slice-runner/)                                 | Execute approved plans by Codex-native implementation slices                                                                  |
| [`slop-detector`](slop-detector/)                               | Detect, score, and rewrite AI-generated or generic text                                                                       |
| [`state-machine`](state-machine/)                               | Model behavior as finite state machines and statecharts; references for TypeScript, XState v5, React, Svelte 5, C, Java, Rust |
| [`targetify`](targetify/)                                       | Rank evidence-backed repo targets before spending scarce premium model attention                                             |
| [`teach-back`](teach-back/)                                     | Teach a session incrementally and verify the human's understanding before advancing                                           |
| [`unrepresentable`](unrepresentable/)                           | Make invalid states unrepresentable in new Rust, TypeScript, or Go types: state enums, newtypes, typestate                    |
| [`update-windows`](update-windows/)                             | Update a Windows PC end to end: winget app upgrades under one elevation, then Windows Update patches and drivers              |

### Claude Code (`-cc`)

| Skill                                                       | Description                                                                        |
| ----------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [`effect-language-service-cc`](effect-language-service-cc/) | Tooling automation for @effect/language-service: diagnostics, quickfixes, codegen  |
| [`null-as-error-cc`](null-as-error-cc/)                     | Audit Effect codebases for silent error swallowing (`catchAll` to sentinel values) |
| [`refactorlib-cc`](refactorlib-cc/)                         | Audit a codebase for handcrafted code replaceable by existing dependencies         |

## Maintenance

A machine installs the commit its lock names, so a push here changes no
machine until that lock moves. A retired skill moves to [`archive/`](archive/).

## License

[MIT](LICENSE)
