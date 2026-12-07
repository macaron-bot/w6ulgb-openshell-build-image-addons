<!--

Copyright (C) 2026 Red Hat, Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

SPDX-License-Identifier: Apache-2.0
-->

# Addons for OpenShell-build-image

This repository builds addon images organized by category under
`addons/<category>/<addon>/`. Agent addons live in `addons/agents/`, developer
tools in `addons/devtools/`, and runtime images in `addons/runtimes/`. New
categories are discovered automatically.
Each addon image is an OCI index with a separate image for every supported
architecture. Addons with libc-specific files also have separate images for each
libc, identified by the `ai.openkaiden.openshell-build-image.libc` descriptor
annotation. Addons that work with either libc omit that annotation. Each selected
image contains only its own files and environment settings.

## Addon catalog metadata

Discover addons by reading `addons/<category>/<name>/addon.yaml`. Use the
directory names for the catalog's `category` and `name` fields. Each file
requires a top-level `apiVersion: v1`, which identifies the manifest format.
In `v1`, the top-level `metadata` mapping has three required, non-empty string
fields.

| Field | Meaning |
| --- | --- |
| `displayName` | Human-readable title shown in the catalog. |
| `description` | Short description of what the addon provides. |
| `version` | Upstream release of the primary tool packaged by the addon. |

`addon.yaml` is the source of truth for these fields. The Rust CLI generates
Containerfiles from each addon's `build.yaml` recipe and supplies
`metadata.version` to the installer as `ADDON_VERSION`.
[Codex metadata](addons/agents/codex/addon.yaml) · [Generate Containerfiles](CONVENTIONS.md)

For the catalog's `image` field, use the published repository
`ghcr.io/openkaiden/openshell-build-image-addons-<name>` followed by `@` and the
digest of its OCI index. Consumers use that index to select their architecture
and libc variant.

## Addon verification

Each addon's `inventory.yaml` lists its installed files and symlink targets by
variant. CI checks the inventory and runs the addon's `test.sh` inside the
built image. The project pins its verification bases in `catalog/images.yaml`.
[Image verification](.github/IMAGE-BUILDS.md#verify-an-addon) · [Shared image catalog](catalog/images.yaml)

## Inspect the published index

This example uses the Codex image published from `main` under the `next` tag:

```sh
ADDON_INDEX=ghcr.io/openkaiden/openshell-build-image-addons-codex:next

skopeo inspect --raw "docker://$ADDON_INDEX" | jq -r '
  .manifests[] |
  [.platform.os + "/" + .platform.architecture,
   .annotations["ai.openkaiden.openshell-build-image.libc"],
   .digest] | @tsv
'
```

`skopeo inspect --raw` prints the index as published, including the libc
annotations on its descriptors. The index has `linux/amd64` and `linux/arm64`
descriptors for both `glibc` and `musl`. To select exactly the `linux/amd64`
and `glibc` image, filter the index by platform and libc annotation and keep
the result in a shell variable:

```sh
ADDON_DIGEST=$(skopeo inspect --raw "docker://$ADDON_INDEX" | jq -r \
  --arg arch amd64 --arg libc glibc '
  [.manifests[] |
    select(.platform.os == "linux" and
           .platform.architecture == $arch and
           .annotations["ai.openkaiden.openshell-build-image.libc"] == $libc) |
    .digest] |
  if length == 1 then .[0] else error("expected exactly one matching addon image") end
')
```

`ADDON_DIGEST` holds the digest of the selected image. Using that descriptor
digest selects the image itself, so a build does not need the other
architecture or libc payloads. Every build produces a new digest and the `next`
tag moves when a build is published, so resolve the digest with the command
above instead of copying one from this documentation.

## Copy the selected image into a base image

Create a `Containerfile` with the amd64/glibc base image you want to extend.
This example uses UBI 10 and takes the digest resolved above as a build
argument:

```Dockerfile
FROM registry.access.redhat.com/ubi10/ubi:latest

ARG ADDON_DIGEST
COPY --from=ghcr.io/openkaiden/openshell-build-image-addons-codex@${ADDON_DIGEST} / /

ENV CODEX_PATH=/usr/local/bin/codex
ENV PATH=/usr/local/bin:${PATH}
```

Build it for the architecture selected from the index, passing the digest:

```sh
podman build --platform linux/amd64 \
  --build-arg ADDON_DIGEST="$ADDON_DIGEST" \
  -t codex-example -f Containerfile .
```

`COPY` transfers the selected image's files, but does not transfer its `ENV`
settings. Set the environment needed by the addon in the final image. For an
addon index without libc annotations, select by architecture and copy all files
from the selected image root. Such addons can be independent of libc, like GitHub
CLI, or intended for a single libc.

See [.github/IMAGE-BUILDS.md](.github/IMAGE-BUILDS.md) for the build and publishing
workflows and how to add an addon or category.
