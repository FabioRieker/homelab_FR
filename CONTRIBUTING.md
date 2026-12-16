<p align="center"><img src="docs/img/sections/contributing.png" alt="Git workflow: from an idea to the main branch" width="100%"></p>

```mermaid
gitGraph
  commit id: "chore: start"
  branch develop
  branch feat/terraform-nodes
  commit id: "feat: add nodes"
  checkout develop
  merge feat/terraform-nodes
  checkout main
  merge develop tag: "v0.1.0"
```

- `main` is the stable version. Only `develop` or `hotfix/*` can be merged into it.
- `develop` collects finished work.
- Each task gets its own branch from `develop`: `feat/`, `fix/`, `docs/`, `ci/`, `chore/`, `refactor/`, `test/` or `build/`.
- Changes reach `main` and `develop` with a green pipeline. The branch rules are [written as code](.github/rulesets/protected-branches.json), ready to import into GitHub.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org): `feat(terraform): add k3s nodes`.

Enable the local hooks once per clone (needs [gitleaks](https://github.com/gitleaks/gitleaks)):

```bash
git config core.hooksPath .githooks
```

---

<p align="center"><a href="README.md">Back to the start</a> &nbsp;|&nbsp; Next: <a href="dashboard/README.md">Dashboard</a></p>
