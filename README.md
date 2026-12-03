# Sebastian's Benchmarked Skills

Reusable AI agent skills, each with a regression eval track record. That track
record is the main artifact, so start there before cloning or running anything.

## Review the evals

The 2026 World Cup has wrapped, but the eval track record lives on and is still
worth a look.

| Dashboard | Best for |
| --- | --- |
| [**Trend dashboard →**](https://bench.visr.dev/repo/github.com/sourishkrout/skills/skills-world-cup-picks-report-evals-regression/trials) | Top-line metrics and regression trends over time |
| [**Harbor dashboard →**](https://world-cup-picks-report-evals.sourishkrout.workers.dev) | The complete historical record of every job and task trial |

Or browse the same history locally after cloning:

```sh {"background":"true","name":"history"}
runme eval view
```

## Use a skill

Choose a skill from this repo:

| Skill | Purpose |
| --- | --- |
| `merge-city` | Maintain agent presence and report confirmed work milestones in Merge City |
| `world-cup-picks-report` | Generate World Cup scoreline reports |
| `bundesliga-fantasy-trader` | Research and manage Bundesliga Fantasy squads |

Install a skill globally (replace the name to select another skill):

```sh
npx skills add -g https://github.com/sourishkrout/skills --skill world-cup-picks-report
```

Or add it through the Claude Code marketplace:

```text
/plugin marketplace add sourishkrout/skills
/plugin install merge-city@sourishkrout-skills
/plugin install world-cup-picks-report@sourishkrout-skills
/plugin install bundesliga-fantasy-trader@sourishkrout-skills
```

Install only the plugins you want. Each marketplace entry points to its own
`skills/<name>/` directory, which contains the skill and separate Claude Code
and Codex plugin manifests. The repository root is a marketplace, with no
single-plugin manifest. Both catalogs (`.claude-plugin/marketplace.json` and
`.agents/plugins/marketplace.json`) list the same independent plugins.

The Codex manifests use `"skills": "./."` to scan the plugin root. Codex
rejects `"./"` as an empty component path; the trailing `.` is required.

---

## Contributing

Everything below is for running, promoting, and deploying the evals locally.

Runme's eval workflow is documented at <https://docs.runme.dev/eval/>.

Skills:

- `merge-city` in `skills/merge-city`
- `world-cup-picks-report` in `skills/world-cup-picks-report`
- `bundesliga-fantasy-trader` in `skills/bundesliga-fantasy-trader`

The eval commands below use `world-cup-picks-report` as an example.

### Run the evals

The regression verifier uses Anthropic-backed LLM judges. Export an Anthropic
API key before running the evals:

```sh
export ANTHROPIC_API_KEY=...
```

Run the full regression eval from the repo root:

```sh {"name":"eval","terminalRows":"34"}
runme eval skills/world-cup-picks-report/evals/regression \
    --agent codex \
    --ak reasoning_effort=xhigh
```

To run only the oracle:

```sh {"name":"oracle","terminalRows":"34"}
runme eval skills/world-cup-picks-report/evals/regression
```

You can substitute another supported agent, such as `cursor-cli`, `claude-code`,
or `openclaw`, for `codex`.

### Promote fresh results

After running an eval, compare the latest local job against the latest
Git-tracked baseline:

```sh
runme eval compare skills/world-cup-picks-report/evals/regression
```

Preview the promotion before committing evidence:

```sh
runme eval promote skills/world-cup-picks-report/evals/regression --latest --dry-run
```

If the result should become the new baseline, stage the related source changes
and promote the eval evidence:

```sh
git add <changed-files>
runme eval promote skills/world-cup-picks-report/evals/regression --latest
```

Promotion records compact eval evidence by default. Use `--artifacts` only when
you need full logs and trial outputs; artifacts can contain sensitive
information. Use `--evidence-only` when promoting eval evidence without source
changes.

Review artifacts before promoting, because the Harbor showcase is public. Push
the promotion commit to `main` and GitHub Actions publishes the fresh results.
