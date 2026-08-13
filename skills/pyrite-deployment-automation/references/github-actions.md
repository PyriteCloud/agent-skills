# GitHub Actions

## Official setup action

The public
[`setup-pyrite-cli`](https://github.com/PyriteCloud/actions/tree/main/setup-pyrite-cli)
action accepts:

```yaml
with:
  version: v0.1.3 # or latest after verifying the current release
```

The public documentation uses `@main`. For production, replace it with a
reviewed full commit SHA:

```yaml
permissions:
  contents: read

steps:
  - name: Setup Pyrite CLI
    uses: PyriteCloud/actions/setup-pyrite-cli@<VERIFIED_FULL_COMMIT_SHA>
    with:
      version: v0.1.3
```

The action repository currently publishes no stable tag or release. `@main`
matches its public documentation and is suitable for inspecting the documented
shape, but it is mutable. Verify the current action before selecting a commit;
do not invent a version tag.

## Authentication caveat

The CLI's normal login is interactive. Do not assume that merely installing the
CLI makes `pyrite deploy` CI-ready. Verify the current publicly supported
non-interactive authentication method before adding a deploy command.

## Secret handling

Use GitHub encrypted secrets with a publicly documented Pyrite authentication
method. Never echo credentials or embed them in workflow YAML or `pyrite.toml`.
