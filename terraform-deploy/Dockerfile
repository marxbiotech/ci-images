# terraform-deploy
#
# Everything a GitOps env repo needs to run `make plan-ci` / `make apply-ci`
# (Terraform with SOPS-encrypted tfvars, kubectl for post-renderers and
# in-cluster jobs, the AWS CLI for EKS auth and S3/CloudFront steps), baked into
# one image so a deploy never downloads tools at deploy time. Consumers pull it
# by digest through the ap-east-2 ECR pull-through cache (prefix `ghcr`),
# falling back to ghcr.io.
#
# Terraform providers are NOT baked in: `terraform init` still fetches them from
# the registry per repo.
#
# Every download is verified at build time against a pinned sha256; Terraform
# additionally against HashiCorp's signed SHA256SUMS (keys/hashicorp.asc,
# primary fingerprint C874 011F 0AB4 0511 0D02 1055 3436 5D94 72D7 468F).
# Bumping a tool means changing its version AND both checksums in one commit.

FROM debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

ARG TARGETARCH

# No update checks or upgrade nags from inside CI.
ENV CHECKPOINT_DISABLE=1

# Pinned to what gitops-github-actions' setup-terraform (unpinned, "latest")
# was installing before this image existed, so adopting the image changes no
# Terraform version under any env repo's state.
ARG TERRAFORM_VERSION=1.17.2
ARG TERRAFORM_SHA256_AMD64=e6f16b2f0b137ee5729caa8c4e79a3bae4ee261acd198a1fcfa8584a6296605b
ARG TERRAFORM_SHA256_ARM64=858e08c181a76b6b223e8c767a8e983922eebe2d062db949a2de66ce040c368c

ARG SOPS_VERSION=3.9.4
ARG SOPS_SHA256_AMD64=5488e32bc471de7982ad895dd054bbab3ab91c417a118426134551e9626e4e85
ARG SOPS_SHA256_ARM64=16564c6b181d88505d9e0dfef62771894293d85cde5884d9b1a843859eee174b

ARG AGE_VERSION=1.2.1
ARG AGE_SHA256_AMD64=7df45a6cc87d4da11cc03a539a7470c15b1041ab2b396af088fe9990f7c79d50
ARG AGE_SHA256_ARM64=57fd79a7ece5fe501f351b9dd51a82fbee1ea8db65a8839db17f5c080245e99f

# Same as gitops-github-actions' env-repo-deploy-arc.yml. kubectl embeds
# kustomize (`kubectl kustomize`), which the Helm post-renderers use.
ARG KUBECTL_VERSION=1.37.3
ARG KUBECTL_SHA256_AMD64=9a1b55af2795b25dd288dbef62387db9b5530087ab918d28c6ad067f2e3cb07c
ARG KUBECTL_SHA256_ARM64=da160b41491cc5c5e575d78bb665810fb900f70fad666d834094b24ec56d304f

ARG AWSCLI_VERSION=2.41.2
ARG AWSCLI_SHA256_AMD64=2db6f80635cf554a506f3b3c1d070937b87526193fb37e0ac80c8705398219da
ARG AWSCLI_SHA256_ARM64=710601ab1a7d15622416e3a6c238dc04a58cce6d920cae3307dbe4667d4f96bb

COPY keys/ /opt/terraform-deploy/keys/

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

# gpgv is installed explicitly: trixie's apt verifies with sqv, so gpgv is no
# longer guaranteed to be present.
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl unzip git jq make gpgv \
 && rm -rf /var/lib/apt/lists/*

RUN case "$TARGETARCH" in \
      amd64) arch=amd64; awsarch=x86_64; sfx=AMD64 ;; \
      arm64) arch=arm64; awsarch=aarch64; sfx=ARM64 ;; \
      *) echo "unsupported TARGETARCH=$TARGETARCH" >&2; exit 1 ;; \
    esac; \
    sha() { local v="$1_SHA256_${sfx}"; echo "${!v}"; }; \
    fetch() { curl -fsSL --retry 3 -o "$2" "$1"; echo "$3  $2" | sha256sum -c -; }; \
    t=$(mktemp -d); cd "$t"; \
    # Terraform: HashiCorp-signed SHA256SUMS must vouch for the pinned zip.
    # gpgv reads only binary keyrings, so dearmor the committed key with sed.
    tf="https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}"; \
    curl -fsSL --retry 3 -o SHA256SUMS "${tf}_SHA256SUMS"; \
    curl -fsSL --retry 3 -o SHA256SUMS.sig "${tf}_SHA256SUMS.72D7468F.sig"; \
    sed -e '1,/^$/d' -e '/^=/,$d' /opt/terraform-deploy/keys/hashicorp.asc | base64 -d > hashicorp.gpg; \
    gpgv --keyring ./hashicorp.gpg SHA256SUMS.sig SHA256SUMS; \
    zip="terraform_${TERRAFORM_VERSION}_linux_${arch}.zip"; \
    fetch "${tf}_linux_${arch}.zip" "$zip" "$(sha TERRAFORM)"; \
    grep -qx "$(sha TERRAFORM)  $zip" SHA256SUMS; \
    unzip -q "$zip" terraform; install -m 0755 terraform /usr/local/bin/terraform; \
    fetch "https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.linux.${arch}" sops "$(sha SOPS)"; \
    install -m 0755 sops /usr/local/bin/sops; \
    fetch "https://github.com/FiloSottile/age/releases/download/v${AGE_VERSION}/age-v${AGE_VERSION}-linux-${arch}.tar.gz" age.tgz "$(sha AGE)"; \
    tar xzf age.tgz; install -m 0755 age/age age/age-keygen /usr/local/bin/; \
    fetch "https://dl.k8s.io/release/v${KUBECTL_VERSION}/bin/linux/${arch}/kubectl" kubectl "$(sha KUBECTL)"; \
    install -m 0755 kubectl /usr/local/bin/kubectl; \
    fetch "https://awscli.amazonaws.com/awscli-exe-linux-${awsarch}-${AWSCLI_VERSION}.zip" awscli.zip "$(sha AWSCLI)"; \
    unzip -q awscli.zip; ./aws/install --bin-dir /usr/local/bin --install-dir /usr/local/aws-cli; \
    cd /; rm -rf "$t"

# Fail the build if any tool is missing or reports the wrong version.
RUN terraform version | head -1 | grep -qx "Terraform v${TERRAFORM_VERSION}" \
 && sops --version --disable-version-check | grep -q "${SOPS_VERSION}" \
 && age --version | grep -qx "v${AGE_VERSION}" \
 && kubectl version --client | grep -q "v${KUBECTL_VERSION}" \
 && kubectl kustomize --help >/dev/null \
 && aws --version | grep -q "aws-cli/${AWSCLI_VERSION}" \
 && jq --version && git --version && make --version | head -1

LABEL org.opencontainers.image.source="https://github.com/marxbiotech/ci-images" \
      org.opencontainers.image.description="Pinned, verified terraform/sops/age/kubectl/aws toolchain for GitOps env repo deploys"

WORKDIR /work
