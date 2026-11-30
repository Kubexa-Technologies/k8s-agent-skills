# Contributing

## Skill Format

Each skill is a directory with a single `SKILL.md` file following this structure:

```
skills/<name>/
  SKILL.md        # Required: the skill content
```

For router skills with sub-skills:

```
skills/<name>/
  SKILL.md        # Router: table of sub-skills + quick map
skills/<name>-<sub>/
  SKILL.md        # Sub-skill: domain-specific content
```

## Guidelines

- **One concern per skill** — A skill should cover one operator, CRD set, or tool.
- **Router pattern for complex projects** — If a project has both CRDs and Helm charts, split into `-operator` and `-helm` sub-skills.
- **Research before writing** — Check the latest release, CRD API versions, and current best practices.
- **Keep it current** — Include version numbers, release dates, and known issues. Update as projects evolve.
- **Examples are mandatory** — Every operation type should have a real YAML or CLI example.
- **Common mistakes section** — Document pitfalls you discovered during research.

## PR Process

1. Fork or branch
2. Add/update skills following the existing pattern
3. Verify the skill loads with your agent tool: `skill(name="<skill-name>")`
4. Open a PR with a clear description of what the skill covers

## npm Package

This repo is published as `@aidas-dev/k8s-agent-skills` on npm. The `bin/skills-link` script handles symlinking skills to agent directories. See [README](README.md#usage) for details.

## Release Process

**One path: tag on the source, and the tag push is the ONLY thing that publishes.**

`origin` is git.kubexa.tech/oss/k8s-agent-skills, the source. GitHub is its public
mirror: `.tekton/k8s-agent-skills-mirror.yaml` copies `main` and every `v*` tag
there, and the tag-triggered workflow on the GitHub side publishes to npm and
creates the GitHub Release.

```bash
# 1. Bump version and create the v-prefixed commit + tag (use npm version, NOT git tag)
npm version patch -m "chore: bump version to %s"
#    ^ Creates commit + tag vX.Y.Z automatically
#    ^ WARNING: Do NOT add [skip ci] — that suppresses the publish workflow

# 2. Push to the source only; the mirror carries both to GitHub
git push origin main --tags
```

Do not push to the `github` remote directly. A commit that exists only on GitHub
is a commit the source does not have, and the next mirror run cannot fast-forward
over it.

### How the publish workflow protects you

- **Tag/version mismatch guard** — if the tag says `v1.9.0` but package.json says `1.8.5`, the workflow fails with a clear error instead of publishing the wrong version.
- **Tag-only trigger** — the publish job has no dispatch or bump path, so a release cannot start from the mirror.
- **No `[skip ci]`** in `npm version` messages — the tag push must trigger the workflows.

### Pitfalls to avoid

| Mistake | Consequence |
|---------|-------------|
| `git tag 1.8.3` (no `v` prefix) | Workflow filter is `tags: 'v*'` — won't trigger |
| `npm version patch -m "msg [skip ci]"` | `[skip ci]` skips ALL workflows including tag-triggered ones |
| `git tag v1.8.5` from wrong commit | Release points to wrong commit. Always use `npm version` which tags HEAD |
| `git tag -d` + `git tag vX.Y.Z` (manual) | Easy to tag wrong commit. Use `npm version` instead.
