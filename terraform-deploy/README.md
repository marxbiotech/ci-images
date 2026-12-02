# terraform-deploy

This image holds the pinned and verified toolchain that GitOps env repos use to run their Terraform deploys (`make plan-ci`, `make apply-ci`). Those deploys currently run through marxbiotech/gitops-github-actions' `env-repo-deploy*.yml`. With this image, a deploy never downloads a tool at deploy time.

| Tool | Version | Verified by | Used for |
|---|---|---|---|
| terraform | 1.17.2 | release sha256, plus HashiCorp-signed `SHA256SUMS` against `keys/hashicorp.asc` | plan / apply |
| sops | 3.9.4 | release sha256 | `sops -d secrets.json > secret.auto.tfvars.json` in overlay Makefiles |
| age | 1.2.1 | sha256 | SOPS decryption key |
| kubectl | 1.37.3 | release sha256 | `kubectl kustomize` Helm post-renderers; in-cluster jobs (e.g. www's `deploy-web.sh`) |
| aws CLI v2 | 2.41.2 | sha256 | EKS auth, S3 sync, CloudFront invalidation |
| jq, git, make, curl, unzip | Debian trixie | apt | Makefiles and scripts |

The image is multi-arch (`linux/amd64` and `linux/arm64`) and runs as any uid.

**Terraform version.** This replaces `hashicorp/setup-terraform` with no version pinned. That action installed whatever Terraform was newest on the day of each run: 1.17.2 until 2026-12-02. So pinning 1.17.2 keeps every env repo on the same version it was already using. From now on, a bump is a deliberate change of this file.

**Not included: Terraform providers.** `terraform init` still downloads providers from the registry on every run, and each repo needs its own providers and versions. That remains a deploy-time dependency on the registry.

## Publishing

`.github/workflows/terraform-deploy.yml` builds the image on every pull request that touches this directory, without pushing. On `main`, it pushes `ghcr.io/marxbiotech/ci-images/terraform-deploy:sha-<commit>` and writes the digest to the run summary. There is no `latest` tag; consumers pin the image by digest.

## Consuming

Pull through the ap-east-2 ECR pull-through cache, and fall back to GHCR with a warning:

```
851725427880.dkr.ecr.ap-east-2.amazonaws.com/ghcr/marxbiotech/ci-images/terraform-deploy@sha256:<digest>
```

Any principal in the account can pull `ghcr/marxbiotech/ci-images/*` through the cache (starkernel-infra-env `ci-images-ecr.tf`). The consuming role still needs `ecr:GetAuthorizationToken` in its own identity policy.

A digest serves deploys during a GHCR outage only after it has been pulled through ECR once.

## Bumping a tool

Change the version and both architecture checksums in `Dockerfile` in the same commit. Take each checksum from the tool's own release checksum file. If the tool publishes none, as with age and the AWS CLI, compute it from the release artifact.

For Terraform, take the checksums from `terraform_<ver>_SHA256SUMS`. The build itself checks that file's HashiCorp signature.
