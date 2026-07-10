# pipeline-platform

Shared CI/CD templates and delivery standards for containerized services.

## Supported engines
- GitHub Actions reusable workflow
- GitLab CI template
- Jenkins declarative pipeline

## Delivery stages
lint/compile → tests → image build → deploy staging

## Consumer example (GitHub Actions)

```yaml
jobs:
  deliver:
    uses: qwertqaze102-prog/pipeline-platform/.github/workflows/container-service.yml@main
    with:
      image-name: ghcr.io/org/my-service
```

## Sample service

```bash
cd examples/service-sample
pip install pytest
pytest -q
```

## License
MIT
