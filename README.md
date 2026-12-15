# pubsub-horizon-ci

Reusable GitHub Actions workflows for building, testing, and publishing [Horizon](https://github.com/telekom/pubsub-horizon) platform components.

## Workflows

| Workflow | Purpose |
|----------|---------|
| `gradle-build.yml` | Build + test Java/Gradle projects with JaCoCo coverage |
| `go-test.yml` | Build + test Go projects with DinD services |
| `golangci-lint.yml` | Go static analysis (shared `.golangci.yml` auto-fetched if not present locally) |
| `docker-publish.yml` | Build Docker image + push to Artifactory + Trivy vulnerability scan |
| `reuse-compliance.yml` | REUSE/SPDX license header check |
| `codeql.yml` | CodeQL SAST (static application security testing) |

## Usage

### Java component (e.g., Starlight)

```yaml
name: CI
on:
  push:

jobs:
  build:
    permissions:
      contents: read
      pull-requests: write
    uses: telekom/pubsub-horizon-ci/.github/workflows/gradle-build.yml@main
    with:
      java-version: "21"

  reuse:
    uses: telekom/pubsub-horizon-ci/.github/workflows/reuse-compliance.yml@main

  codeql:
    permissions:
      contents: read
      security-events: write
    uses: telekom/pubsub-horizon-ci/.github/workflows/codeql.yml@main
    with:
      languages: '["java-kotlin"]'

  publish:
    needs: [build]
    permissions:
      contents: write # Trivy submits image dependencies on main
    uses: telekom/pubsub-horizon-ci/.github/workflows/docker-publish.yml@main
    with:
      component: starlight
      language: java
      build-args: "DOCKER_BASE_IMAGE=artifactory.devops.telekom.de/tardis-oci-local/tardis/infra/build/pandora-java-21:1.0.0"
    secrets:
      REGISTRY_USERNAME: ${{ secrets.ARTIFACTORY_O28M_PUSH_USER }}
      REGISTRY_PASSWORD: ${{ secrets.ARTIFACTORY_O28M_PUSH_TOKEN }}
```

### Go component (e.g., Golaris)

```yaml
name: CI
on:
  push:

jobs:
  build:
    uses: telekom/pubsub-horizon-ci/.github/workflows/go-test.yml@main
    with:
      test-tags: "testing"
      test-flags: "-v -p 1"

  lint:
    uses: telekom/pubsub-horizon-ci/.github/workflows/golangci-lint.yml@main

  reuse:
    uses: telekom/pubsub-horizon-ci/.github/workflows/reuse-compliance.yml@main

  codeql:
    permissions:
      contents: read
      security-events: write
    uses: telekom/pubsub-horizon-ci/.github/workflows/codeql.yml@main
    with:
      languages: '["go"]'

  publish:
    needs: [build]
    permissions:
      contents: write # Trivy submits image dependencies on main
    uses: telekom/pubsub-horizon-ci/.github/workflows/docker-publish.yml@main
    with:
      component: golaris
      language: go
    secrets:
      REGISTRY_USERNAME: ${{ secrets.ARTIFACTORY_O28M_PUSH_USER }}
      REGISTRY_PASSWORD: ${{ secrets.ARTIFACTORY_O28M_PUSH_TOKEN }}
```

## Security Scanning

### Trivy (container vulnerabilities)

Built into `docker-publish.yml`, two steps:

- **`Scan image`** runs on every image `docker-publish` builds (branches, tags, `main`). It checks OS packages and libraries for CRITICAL/HIGH vulnerabilities and prints a table in the job log. `TRIVY_IGNORE_STATUS` ignores findings with no vendor fix yet (`affected`), `not_affected` and `under_investigation`. Findings marked `end_of_life`, `will_not_fix` or `fix_deferred` stay visible on purpose: no fix will arrive, so the package has to be replaced.
- **Warn-only for now:** findings mark `Scan image` as failed, but the job and the workflow stay green (`continue-on-error: true`). Removing that line makes findings block the build for every caller.
- **`Submit image dependencies`** runs on `main` only. It sends the image's OS packages to the GitHub dependency graph (feeds Dependabot alerts). The caller must grant `contents: write` on the publish job (see usage examples). Without it GitHub answers `403 Resource not accessible by integration`, and the step still shows green.

### CodeQL (SAST)

Caller adds `codeql.yml` job with the target language(s):
```yaml
  codeql:
    permissions:
      contents: read
      security-events: write
    uses: telekom/pubsub-horizon-ci/.github/workflows/codeql.yml@main
    with:
      languages: '["java-kotlin"]'  # or '["go"]' or '["java-kotlin","go"]'
```

Results appear in GitHub Security > Code scanning alerts.

Alternative without a workflow job: enable CodeQL **default setup** in the repository settings (Settings > Code security), as Vortex does.

### Platform-level (automatic, no config)

- **Secret scanning** — auto-enabled on all public telekom org repos
- **Dependabot alerts** — scans `go.mod` / `build.gradle` for vulnerable dependencies
- **Xray** — JFrog scans images automatically on push to Artifactory

## Registry

Images are pushed to JFrog Artifactory:

```
artifactory.devops.telekom.de/tardis-oci-local/tardis/components/horizon/<component>:<tag>
```

### Image tagging

| Git ref | Image tag |
|---------|-----------|
| Tag `3.1.0` | `3.1.0` |
| Branch `main` | `latest` |
| Branch `feat/xyz` | `feat-xyz` |
| Any other ref | `sha-<first 8 chars of commit>` |

Tag format matches GitLab's `CI_COMMIT_REF_SLUG` (lowercase, `/` and `.` → `-`, max 63 chars).

### Pulling images

From company intranet (no auth needed):
```
trusted.artifactory.devops.telekom.de/mcicd-internal-oci/tardis/components/horizon/<component>:<tag>
```

From external / GitHub runners (auth required):
```
artifactory.devops.telekom.de/tardis-oci-local/tardis/components/horizon/<component>:<tag>
```

## Secrets

These are org-level GitHub secrets (already configured on all Horizon repos):

| Secret | Value |
|--------|-------|
| `ARTIFACTORY_O28M_PUSH_USER` | Artifactory service account username |
| `ARTIFACTORY_O28M_PUSH_TOKEN` | Artifactory service account token |

## Permissions

Reusable workflows cannot escalate permissions — the caller must provide them via
`jobs.<job_id>.permissions`.

> **NB!** A `permissions:` block inside a reusable workflow overrides the caller's,
> restricting it further (it can never add a scope). Leave the block out of the reusable
> workflow and only document the required permissions here — otherwise the caller's grant
> is silently dropped and the job fails with
> `Resource not accessible by integration`.

| Job | Required permissions |
|-----|---------------------|
| `gradle-build` (with JaCoCo) | `contents: read`, `pull-requests: write` |
| `codeql` | `contents: read`, `security-events: write` |
| `docker-publish` | `contents: write` (Trivy dependency submission on `main`) |
| `go-test`, `golangci-lint`, `reuse-compliance` | `contents: read` (default) |

## Components

| Component | Language | Repo |
|-----------|----------|------|
| Starlight | Java | [pubsub-horizon-starlight](https://github.com/telekom/pubsub-horizon-starlight) |
| Comet | Java | [pubsub-horizon-comet](https://github.com/telekom/pubsub-horizon-comet) |
| Galaxy | Java | [pubsub-horizon-galaxy](https://github.com/telekom/pubsub-horizon-galaxy) |
| Pulsar | Java | [pubsub-horizon-pulsar](https://github.com/telekom/pubsub-horizon-pulsar) |
| Golaris | Go | [pubsub-horizon-golaris](https://github.com/telekom/pubsub-horizon-golaris) |
| Vortex | Go | [pubsub-horizon-vortex](https://github.com/telekom/pubsub-horizon-vortex) |
| Quasar | Go | [pubsub-horizon-quasar](https://github.com/telekom/pubsub-horizon-quasar) |

## Base image

Java components use a custom base image with gcompat and DT CA certificates:

```
artifactory.devops.telekom.de/tardis-oci-local/tardis/infra/build/pandora-java-21:1.0.0
```

## License

[Apache-2.0](LICENSE)
