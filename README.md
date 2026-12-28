# pipeline-platform

[![ci](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/qwertqaze102-prog/pipeline-platform/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
![CI/CD](https://img.shields.io/badge/Engines-GHA%20%7C%20GitLab%20%7C%20Jenkins-38bdf8?style=flat-square)

Shared CI/CD templates and delivery standards for containerized services across multiple CI engines.

## Delivery Stages

```mermaid
flowchart LR
    LINT["Lint / Compile"] --> TEST["Unit Tests (pytest)"] --> BUILD["Docker Build"] --> DEPLOY["Deploy Staging"]
```

## Supported Engines

| Engine | Template |
| :--- | :--- |
| **GitHub Actions** | [`.github/workflows/container-service.yml`](./.github/workflows/container-service.yml) (reusable `workflow_call`) |
| **GitLab CI** | [`gitlab-ci/templates/container.yml`](./gitlab-ci/templates/container.yml) |
| **Jenkins** | [`jenkins/Jenkinsfile`](./jenkins/Jenkinsfile) |

## Reusable Workflow Inputs (GitHub Actions)

| Input | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `image-name` | `string` | yes | — | Target container image (e.g. `ghcr.io/org/my-service`) |
| `python-version` | `string` | no | `'3.12'` | Python runtime version for tests |

## Consumer Example

```yaml
jobs:
  deliver:
    uses: qwertqaze102-prog/pipeline-platform/.github/workflows/container-service.yml@main
    with:
      image-name: ghcr.io/org/my-service
```

## Sample Service

```bash
cd examples/service-sample
pip install pytest
python -m pytest -q
```

Standards documented in [docs/standards.md](./docs/standards.md).

## Related

Part of the **[devops-portfolio-hub](https://github.com/qwertqaze102-prog/devops-portfolio-hub)** engineering suite.

## License

[MIT](./LICENSE)
