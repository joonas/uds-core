<!-- Copyright 2026 Defense Unicorns -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later OR LicenseRef-Defense-Unicorns-Commercial -->

# K3d + Full UDS Core Release Baseline Checkpoint

This Zarf package captures a running K3d cluster (named `uds`) with the latest released full UDS Core (`bundles/k3d-standard/uds-upgrade-test-config.yaml`) and release test resources pre-deployed, wrapping its committed container and volumes into a rehydratable checkpoint package with split OCI component layers.

> [!CAUTION]
> *KNOWN ISSUE*: ARM64 builds of this package do not properly enforce network policies in GitHub CI. There may be additional unexpected behavior and issues with ARM64 builds.

## OCI publishing layout

To keep private Chainguard (`unicorn`) images strictly in private repositories, checkpoints are published per flavor using `tasks/utils.yaml:determine-repo`:

- `upstream`: `ghcr.io/defenseunicorns/packages/uds/checkpoints/k3d-core-full-dev:<version>-upstream`
- `unicorn`: `ghcr.io/defenseunicorns/packages/private/uds/checkpoints/k3d-core-full-dev:<version>-unicorn`

## Creating this package

1. Deploy the latest full UDS Core release and test resources onto a K3d cluster named `uds`:

```sh
uds run -f tasks/deploy.yaml latest-bundle-release --set FLAVOR=upstream
uds run -f tasks/deploy.yaml latest-release-test-resources --set FLAVOR=upstream
```

2. Create the checkpoint package (reuses `packages/checkpoint-dev/checkpoint.sh` with a distinct `CHECKPOINT_IMAGE` tag):

```sh
uds run -f tasks/create.yaml checkpoint-full-package --set FLAVOR=upstream
```

## Deploying this package

```sh
uds zarf package deploy <path-to-zarf-tarball> --set-variables K3D_HTTPS_PORT="${UDS_K3D_HTTPS_PORT:-443}" --confirm
```

> [!NOTE]
> The prerequisites for this package are the same as `uds-k3d` and you do not need to have a cluster running prior to deploying it. Pass `K3D_HTTPS_PORT=127.0.0.1:443` on GitHub-hosted runners where `127.0.0.2:443` may be occupied by the runner proxy.
