# ci-images

Container images that marxbiotech CI pipelines run in.

Each image serves one use case and lives in its own directory with its own
publish workflow (`.github/workflows/<image>.yml`). Images are deliberately not
merged: their dependencies upgrade on different schedules, and a bump in one
must never change another's digest.

| Image | Use case |
|---|---|
| [`helmfile-deploy`](helmfile-deploy/) | `helmfile sync` with helm-secrets/SOPS against EKS (moltbot env repos, actions-runner-env) |
| [`terraform-deploy`](terraform-deploy/) | `make plan-ci` / `make apply-ci` Terraform deploys of GitOps env repos (gitops-github-actions `env-repo-deploy*.yml`) |

## Conventions

- Published to `ghcr.io/marxbiotech/ci-images/<image>`, tagged `sha-<commit>`.
  There is no `latest`; consumers pin a digest.
- Consumers pull through the ap-east-2 ECR pull-through cache
  (`851725427880.dkr.ecr.ap-east-2.amazonaws.com/ghcr/marxbiotech/ci-images/<image>@sha256:…`)
  and fall back to ghcr.io with a warning, so a GitHub outage does not block a
  deploy once a digest is cached.
- Every tool is pinned to a version and verified at build time (release
  checksum or signature). Bumping a tool changes its version and its checksums
  in the same commit.
- Pull requests build every architecture without pushing; `main` publishes.
