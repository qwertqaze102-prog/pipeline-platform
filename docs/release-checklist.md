# Release Checklist

Reusable checklist for services using `pipeline-platform` templates:

1. **Pull Request checks green:** lint, unit tests, Dockerfile `hadolint`, and container build pass.
2. **Version tag:** create an annotated semantic tag (`git tag -a vX.Y.Z -m "vX.Y.Z" && git push origin vX.Y.Z`).
3. **Immutable image verification:** confirm multi-arch digest (`linux/amd64`, `linux/arm64`) is published to GHCR and signed with keyless `cosign`.
4. **Rollback readiness:** keep the previous digest pinned in GitOps so reverting a single commit restores service.
5. **Post-release check:** monitor `/healthz`, 5xx error ratio, and p95 latency for at least 15 minutes after rollout.
