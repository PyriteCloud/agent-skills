# Repository Guide for Coding Agents

## Project overview

This repository is a public-safe, source-grounded bundle of Agent Skills for
Pyrite Cloud. It contains Markdown knowledge and operating guidance, not an
executable Pyrite service or the source code for the Pyrite CLI, API, Terraform
provider, or GitHub Actions.

The bundle currently contains eight skills under `skills/`. Each skill has a
`SKILL.md` manifest and a small set of supporting documents under
`references/`. The skills cover platform knowledge, service management,
observability, troubleshooting, resource optimization, CLI usage, deployment
automation, and migration.

The routing architecture is intentional:

- `pyrite-platform-knowledge` owns foundational concepts and directs
  action-oriented requests to specialized skills.
- `pyrite-service-management`, `pyrite-observe-service`,
  `pyrite-troubleshoot`, and `pyrite-optimize-resources` separate mutations,
  read-only analysis, failure diagnosis, and optimization.
- `pyrite-cli-commands`, `pyrite-deployment-automation`, and `pyrite-migrate`
  own interface-specific commands, repeatable delivery workflows, and staged
  platform moves.

## Repository layout

- `README.md`: human-facing bundle summary, skill catalog, knowledge policy,
  and safety model.
- `skills/<skill-name>/SKILL.md`: entry point, routing description, workflow,
  safety boundaries, and links to the references for one skill.
- `skills/<skill-name>/references/*.md`: detailed knowledge loaded only when it
  is relevant to a request.
- `.agents/skills/create-agentsmd/`: repository-maintenance helper, not one of
  the distributed Pyrite skills.
- `skills-lock.json`: provenance lock for installed repository-maintenance
  skills. Change it only when the corresponding helper installation changes.

There is no nested `AGENTS.md` at present, so this file applies to the whole
repository.

## Knowledge and source policy

Use this authority order for technical claims:

1. User-authorized live Pyrite state and tool schemas.
2. Current official public Pyrite documentation and released behavior.
3. Necessary user-facing behavior verified in public Pyrite repositories.
4. Generic cloud-native knowledge.

Mutable facts include regions, plans, quotas, prices, versions, Terraform
resources, action names, feature availability, API fields, and status values.
Verify those facts against a current authoritative public source before adding
or changing them. Never allow a bundled snapshot to override live state.

Keep these snapshot relationships coherent:

- The repository snapshot date is recorded in `README.md`.
- CLI-specific snapshot/version claims appear in `pyrite-cli-commands` and in
  cross-cutting interface or automation references.
- Terraform and GitHub Actions capability claims must match the verified
  provider and action surfaces described in their owning references.

When a verified fact changes, search the entire repository for the old value or
claim and update every affected skill. Include only the public behavior needed
to help the user. Public source availability alone does not justify reproducing
infrastructure, private topology, authentication internals, non-public
endpoints, or implementation-specific schemas. Distinguish observed facts from
inference.

## Setup and development workflow

No project dependency installation, database setup, build, development server,
or generated-code step is required. Work directly with the Markdown and JSON
files using a UTF-8-capable editor. The validation commands below use Git and
Ruby's standard-library YAML parser; repository searches use `rg` (ripgrep).

Before editing a skill:

1. Read its complete `SKILL.md` and only the references relevant to the change.
2. Read adjacent skills when routing boundaries or duplicated platform facts
   may be affected.
3. Inspect `README.md` if the set, purpose, or top-level policy of the bundle
   changes.
4. Search for all copies of a versioned or capability claim before editing it;
   for example, use `rg -n '0\.1\.3|pyrite_project|setup-pyrite-cli' README.md skills`.

To add a skill:

1. Create `skills/<kebab-case-name>/SKILL.md`.
2. Add YAML frontmatter with `name`, `description`, and `metadata`. Keep
   `metadata.author` and `metadata.version` consistent with the existing
   bundle.
3. Make the frontmatter `name` exactly match the directory name.
4. Put durable detail in `references/*.md`; keep `SKILL.md` focused on routing,
   workflow, guardrails, boundaries, and reference navigation.
5. Keep repository-wide disclosure policy here; add a skill-specific current-state
   check only when mutable facts directly affect that skill's output.
6. Link references with paths relative to the owning `SKILL.md`.
7. Add or update the skill row in `README.md`.

Do not modify `.agents/` or `skills-lock.json` as part of ordinary Pyrite skill
content work.

## Content and style conventions

- Use standard Markdown, sentence-case headings, short paragraphs, hyphenated
  lists, and numbered lists for ordered workflows.
- Each `SKILL.md` starts with YAML frontmatter bounded by `---`, followed by one
  H1 title matching the human-readable skill name.
- Write frontmatter descriptions as routing criteria: state what the skill does,
  the topics it covers, and when an agent should use it.
- Prefer lowercase kebab-case for directories and reference filenames.
- Use relative Markdown links for repository files. Add a language identifier
  to fenced code blocks when one is applicable.
- Put commands, file names, field names, status values, and literal identifiers
  in backticks. Use placeholders such as `<service-id>` instead of realistic
  credentials or tenant data.
- Give exact, supported public commands and user-facing schemas. Do not invent
  desired CLI commands, MCP/API fields, Terraform resources, GitHub Actions,
  status values, or platform capabilities.
- Qualify snapshot-bound statements with their scope and version. Direct readers
  to live verification for facts that can change.
- Keep references cohesive and avoid copying the same detailed fact into many
  files. The owning skill should contain the detail; other skills should route
  to it or state only the cross-cutting guardrail.
- Preserve the bundle's operational safety pattern: understand, inspect, plan,
  validate, execute, and verify. Read-oriented skills must not imply mutations,
  and mutation guidance must address destructive or hard-to-reverse effects.
- Never include secrets, tokens, raw credentials, private infrastructure data,
  internal topology/technology details, non-public endpoints, authentication
  internals, implementation-specific schemas, or real customer identifiers.

## Validation and testing

There is no automated test suite, linter configuration, or CI workflow in this
repository. Validate every content change from the repository root.

Check whitespace and patch formatting:

```sh
git diff --check
```

Validate that each skill has parseable YAML frontmatter, the expected keys, and
a `name` matching its directory:

```sh
ruby -ryaml -e 'Dir["skills/*/SKILL.md"].sort.each { |f| text = File.read(f); match = text.match(/\A---\n(.*?)\n---\n/m) or abort("#{f}: missing YAML frontmatter"); data = YAML.safe_load(match[1]); %w[name description metadata].each { |key| abort("#{f}: missing #{key}") unless data.key?(key) }; %w[author version].each { |key| abort("#{f}: missing metadata.#{key}") unless data["metadata"].key?(key) }; expected = File.basename(File.dirname(f)); abort("#{f}: name #{data["name"].inspect} != #{expected.inspect}") unless data["name"] == expected }; puts "validated #{Dir["skills/*/SKILL.md"].length} skill manifests"'
```

Validate local Markdown links:

```sh
ruby -e 'files = Dir["{AGENTS.md,README.md,skills/**/*.md}"]; count = 0; files.each { |f| File.read(f).scan(/\[[^\]]+\]\(([^)]+)\)/).flatten.each { |link| next if link.match?(%r{\A(?:https?://|#)}); target = File.expand_path(link.split("#", 2).first, File.dirname(f)); abort("#{f}: broken link #{link}") unless File.file?(target); count += 1 } }; puts "validated #{count} relative Markdown links"'
```

After automated checks, manually verify that:

- every link is attached to the intended text and reference;
- examples agree with the prose and use only verified interfaces;
- routing between related skills remains unambiguous;
- versioned claims are consistent across the bundle;
- `README.md` still lists every distributed skill and accurately summarizes it;
- the final diff contains no unrelated user changes.

## Build and deployment

This repository has no build artifact or documented publishing/deployment
command. Do not interpret deployment commands described inside the skills as
commands for deploying this repository. If a distribution or release workflow
is added later, document its exact commands and required checks here.

## Change and review guidelines

- Keep changes scoped to the requested skill or policy, plus necessary
  cross-references and catalog updates.
- Preserve user-authored work already present in the worktree.
- Add or revise reference material when a behavior change would otherwise make
  an example, limitation, or safety warning stale.
- In the handoff, identify the skills and references changed, the authoritative
  evidence used for mutable facts, and the validation commands run.
- No commit-message, branch-name, or pull-request-title convention is currently
  defined in this repository. Do not invent one; follow the user's requested
  workflow and any hosting-platform requirements.
