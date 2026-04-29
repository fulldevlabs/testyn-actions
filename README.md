# Testyn Actions

Reusable composite GitHub Actions for FullDevLabs repositories.

Use the moving major tag for consumers:

```yaml
uses: fulldevlabs/testyn-actions/setup-node-pnpm@v1
```

## Matrix

| Action | FDL repo | Example yml |
| --- | --- | --- |
| `setup-node-pnpm` | `fulldevlabs/testyn`, `fulldevlabs/fulldevsuite` | Setup example below. |
| `lint` | `fulldevlabs/testyn`, `fulldevlabs/runyn` | `uses: fulldevlabs/testyn-actions/lint@v1` |
| `test-with-reporter` | `fulldevlabs/testyn`, `fulldevlabs/fulldevsuite` | See Vitest example below. |
| `docker-build-push` | `fulldevlabs/fulldevsuite`, `fulldevlabs/vaultyn` | See GHCR example below. |

## Examples

```yaml
name: CI
on: [push, pull_request]
jobs:
  setup:
    runs-on: ubuntu-latest
    steps:
      - uses: fulldevlabs/testyn-actions/setup-node-pnpm@v1

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: fulldevlabs/testyn-actions/lint@v1
```

```yaml
name: Testyn
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: fulldevlabs/testyn-actions/test-with-reporter@v1
        with:
          project-slug: fulldevsuite
          api-token: ${{ secrets.TESTYN_API_TOKEN }}
          layer: backend
```

```yaml
name: Docker
on:
  push:
    branches: [main]
jobs:
  image:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: fulldevlabs/testyn-actions/docker-build-push@v1
        with:
          image: ghcr.io/fulldevlabs/fulldevsuite-web
          github-token: ${{ secrets.GITHUB_TOKEN }}
          context: .
          file: apps/web/Dockerfile
```
