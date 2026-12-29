**Atto agent references** · [atto-root-prompt.md](https://gist.github.com/ORESoftware/5651b3aa82d77a4c41c7842771c267d0) · [atto-lang.md](https://gist.github.com/ORESoftware/cc7f76c0b74192c8101853693ad08cf5)

<!-- org-merge-review-policy:begin -->
> **Agent/PR governance:** Read [Oreslang central AGENTS.md](https://github.com/ores-truffle-oreslang/.github/blob/main/AGENTS.md). **Drafts:** at 72h of the CURRENT Draft cycle (creation if opened Draft; latest genuine Ready→Draft otherwise), automatically mark Ready when exact-head material tests PASS and no `keep-as-draft`, `not-ready`, or legacy `keep-draft` label is present. Recheck labels and CI before promotion; **Ready review clock then starts at zero**. Ready <72h: Codex/ChatGPT + Claude/Opus + `ORESoftware` + `the1mills`; Ready 72–240h: one verified independent reviewer and passing CI, no conflicts, mandatory competing/overlapping PR audit with semantic updates to current or competing PRs; Ready ≥240h: fresh post-boundary four-party review. Returning to Draft resets Ready cycle. Never bypass GitHub protections or game lifecycle events. **AttoLang migration:** [atto-lang](https://github.com/atto-lang) is primary; no exact counterpart is confirmed. Check the [migration map](https://github.com/ores-truffle-oreslang/.github/blob/main/governance/atto-migration-map.json) and choose a destination explicitly; never assume parity.
<!-- org-merge-review-policy:end -->

# AGENTS.md

This file provides guidance for AI agents working with the Linguist repository.

## Project Overview

Linguist is a Ruby library used on GitHub.com to:
- Detect blob languages
- Ignore binary and vendored files
- Suppress generated files in diffs
- Generate language breakdown graphs

It's packaged as the `github-linguist` gem and includes CLI tools: `github-linguist` and `git-linguist`.

## Key Files and Directories

| Path | Purpose |
|------|---------|
| `lib/linguist/languages.yml` | Master list of all languages, extensions, filenames, and their properties |
| `lib/linguist/heuristics.yml` | Rules for disambiguating files with shared extensions |
| `lib/linguist/heuristics.rb` | Ruby code implementing heuristic logic |
| `lib/linguist/classifier.rb` | Centroid-based classifier for language detection |
| `samples/` | Sample code files for each language (used by classifier) |
| `grammars.yml` | Lists all TextMate grammars used for syntax highlighting |
| `vendor/` | Contains grammar submodules and cached license files for the grammars |
| `script/` | Utility scripts for maintenance tasks |

## Development Environment

Use GitHub Codespaces or the dev container for the easiest setup. The environment includes Ruby, Node.js, Docker, and all required dependencies.

To bootstrap locally:
```bash
script/bootstrap
```

To run Linguist from the repo:
```bash
bundle exec bin/github-linguist --breakdown
```

## Common Tasks

### Adding a Language Extension
1. Add extension to the language entry in `lib/linguist/languages.yml` (alphabetical order, case-sensitive; primary extension first)
2. Add sample files to `samples/<Language>/`
3. If extension is shared with another language, ensure there are at least two samples and add a heuristic in `lib/linguist/heuristics.yml`

### Adding a New Language
1. Add entry to `lib/linguist/languages.yml` (omit `language_id` initially)
2. Add grammar: `script/add-grammar <grammar-url>`
3. Add samples to `samples/<Language>/`
4. Generate ID: `script/update-ids`
5. If an extension is shared with another language, ensure there are at least two samples and add a heuristic in `lib/linguist/heuristics.yml`

### Replacing a Grammar
```bash
script/add-grammar --replace <GrammarName> <new-grammar-url>
```

### Important Scripts
- `script/bootstrap` - Install dependencies
- `script/add-grammar` - Add or replace TextMate grammars
- `script/update-ids` - Generate unique language IDs
- `script/cross-validation` - Test the classifier
- `script/cibuild` - CI build script

## Testing

Run tests with:
```bash
bundle exec rake test
```

Test the classifier:
```bash
bundle exec script/cross-validation --test
```

Always ensure tests pass before submitting changes. GitHub Actions runs tests on all PRs.

## Coding Conventions

- **Ruby style**: Follow existing code patterns in the repository
- **languages.yml**: Keep alphabetically sorted (case-sensitive, uppercase before lowercase) with the comment at the top. Use the comment at the top to determine the fields to add for a language.
- **Extensions in languages.yml**: Keep alphabetically sorted (case-sensitive, uppercase before lowercase); primary extension first
- **Samples**: Use real-world code examples, not "Hello World" and other common examples used in tutorials
- **Heuristics**: Write patterns to minimize false positives. Patterns must be linear, safe from ReDoS attacks, and RE2 compatible. All heuristics must have tests.
- **Don't refactor unrelated code.** Keep changes scoped to the task at hand.

## Generated and script maintained files — do not edit by hand

- `.gitmodules`
- `grammars.yml`
- all files in `vendor/`

These are all maintained by the `script/add-grammars` script.

## PR Requirements

All PRs must:
1. Use the provided PR template. Irrelevant sections may be removed.
2. Link to GitHub search results showing in-the-wild usage, excluding forks, for each extension being added (minimum 2000 files for common extensions, 200 for once-per-repo files or extensions).
3. Link to the original source of any samples added. This must not be a link to the fork of Linguist used for the contribution.
4. State the license of any sample code added individually.
5. Pass all CI tests.

Do not open a PR if any of the above conditions are not met and notify the user why the PR has not been created.

## Usage Requirements for New Languages/Extensions

- At least 2000 files indexed on GitHub (or 200 for once-per-repo files like Makefile), excluding forks
- Reasonable distribution across unique `user/repo` combinations
- High-proportion users may be filtered out during assessment

## Grammar Requirements

Only add grammars with approved licenses (see `vendor/licenses/config.yml` for the list). TextMate-compatible grammars are used for syntax highlighting.

## Key Dependencies

- `charlock_holmes` - Character encoding detection (requires ICU)
- `rugged` - libgit2 bindings for Ruby
- Docker - Required for grammar operations

## AI authorship and model provenance

Follow the [canonical AttoLang policy](https://github.com/atto-lang/.github/blob/main/AGENTS.md#ai-authorship-and-model-provenance) on every AI-created or AI-assisted change.

- End each AI-assisted commit message with a blank line and these Git trailers, one per line. Replace placeholders with runtime-reported values. Use `unknown` for unavailable fields. Never infer a model from an account, tool, writing style or requested alias.

```text
AI-Participation: <assisted|generated>
AI-Assisted: true
AI-Provider: <provider>
AI-Model: <exact-model-id>
AI-Agent: <agent-or-harness>
AI-Role: <contribution>
AI-Attribution: self-reported
```

- Use `generated` for agent-authored changes and `assisted` for human-authored changes with material AI help. Human-only work may declare `none` without model fields. Missing evidence means unknown. Prefer trusted launcher or provider records to self-identification.
- In every PR you open or update, maintain an **AI provenance** section listing each contributor's provider, model, agent, role and evidence level. Distinguish who opened the PR from who wrote, tested, reviewed or integrated the change. Include a JSON object between `<!-- ai-provenance:start -->` and `<!-- ai-provenance:end -->` with `schema_version: 1`, `participation` and an `agents` array of provider, model, agent, role and attribution records. Include subagents. Identify your model in AI reviews separately.
- Apply the corresponding lowercase PR labels `ai:<participation>`, `ai-provider:<provider>`, `model:<model>`, `agent:<agent>`, `ai-role:<role>` and `provenance:self-reported`. Use `authorship:multi-model` for multiple contributing models. Never use review or approval labels for authorship. Preserve other contributors' labels and all governance holds. If labels are unavailable or unauthorized, record the missing labels in the PR and report the gap.
- Preserve attribution through amendments, rebases, cherry-picks, conflict resolution and squash merges. Retain each contributor's role and add your own. Never claim verified identity without independent evidence. Keep human Git identities intact and omit secrets, private prompts and sensitive identifiers. Attribution never substitutes for tests or approvals.
