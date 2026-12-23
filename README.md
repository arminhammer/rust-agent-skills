# rust-agent-skills

## Install

`rust-engineering` also uses the [`rust-best-practices`](https://www.skills.sh/apollographql/skills/rust-best-practices) skill, which is installed separately:

```bash
npx skills add arminhammer/rust-agent-skills --skill rust-engineering -g
npx skills add apollographql/skills --skill rust-best-practices -g
```

## Optional verification

For Rust systems where correctness depends on event order or partial failure,
`rust-engineering` recommends the [`verify-local` skill and toolbox](https://github.com/s1liconcow/verify-local).
You can apply the same testing principles with deterministic integration tests.
Only projects with a verification manifest add the [conditional verification task](rust-engineering/references/repo-practices.md#6-bounded-verification) to their gate.
