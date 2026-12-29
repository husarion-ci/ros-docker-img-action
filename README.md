# ros-docker-img-action

Reusable workflow that builds ROS Docker images and publishes them on Docker Hub. The tags contain the ROS distribution, the package version and the date.

Each platform is built on its own native runner. When all of them have succeeded, they are published together as one multi-platform image. If one fails, no tag changes.

## Usage

```yaml
name: Build Docker

on:
  workflow_dispatch:
    inputs:
      build_type:
        description: Is it a "development" or a "stable" release?
        required: true
        type: choice
        default: development
        options: [development, stable]
      target_release:
        description: '[stable] Version of the existing image (e.g. 1.0.12)'
        type: string
      target_date:
        description: '[stable] Date of the existing image (YYYYMMDD)'
        type: string
  repository_dispatch:
    types: [rebuild]
  pull_request:
    types: [closed]

jobs:
  build:
    uses: husarion-ci/ros-docker-img-action/.github/workflows/build.yaml@v1.0
    with:
      main_branch_name: ros2
      build_type: ${{ inputs.build_type || 'development' }}
      ros_distro: jazzy
      platforms: linux/amd64, linux/arm64
      target_distro: jazzy
      target_release: ${{ inputs.target_release }}
      target_date: ${{ inputs.target_date }}
    secrets:
      dockerhub_username: ${{ secrets.DOCKERHUB_USERNAME }}
      dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
```

The image is built from the commit that started the workflow. To build several images, add one job per image or use a `matrix`.

## Published tags

| Started by | Branch | Tags of `husarion/<repo_name>` |
| - | - | - |
| `workflow_dispatch`, `repository_dispatch` or a merged pull request | main | `<distro>-nightly`, `<distro>-<version>-<date>` |
| `workflow_dispatch` with `build_type: stable` | main | `<distro>`, `<distro>-nightly`, `<distro>-<version>`, `<distro>-<version>-<date>-stable` |
| `workflow_dispatch` | any other | `<distro>-<branch>`, or `<distro>-<branch>-<suffix>` |

Any other event publishes nothing. `prefix` goes before `<distro>`.

- `<version>` is the content of `/version.txt` in the image, so an image built on the main branch must have this file.
- A stable release builds nothing. It adds the tags to the existing `<distro>-<target_release>-<target_date>` image.

## Inputs

| Name | Default | Description |
| - | - | - |
| `main_branch_name` | `main` | Branch that publishes the nightly and stable images |
| `dockerfile` | `Dockerfile` | Path to the Dockerfile |
| `repo_name` | GitHub repository name without `-docker` | Docker Hub repository |
| `prefix` | - | Tag prefix, also the `PREFIX` build argument |
| `build_type` | `development` | `development` or `stable` |
| `branch_name` | `main` | `BRANCH_NAME` build argument |
| `ros_distro` | `jazzy` | ROS distribution, also the `ROS_DISTRO` build argument |
| `platforms` | `linux/amd64, linux/arm64` | Platforms to build |
| `amd64_runner` | `ubuntu-24.04` | Runner of the `linux/amd64` build |
| `arm64_runner` | `ubuntu-24.04-arm` | Runner of the `linux/arm64` build |
| `build_args` | - | Additional build arguments, one `NAME=value` per line |
| `cache` | `false` | Reuse the layers of the last published image, see below |
| `cache_branch` | - | Additional branch whose image is used as a cache |
| `feature_branch_tag_suffix` | - | Suffix of the tag published from a branch other than main |
| `target_distro`, `target_release`, `target_date` | - | Existing image to release as stable |

Secrets: `dockerhub_username`, `dockerhub_token` and the optional `build_secrets` (BuildKit secrets, one `NAME=value` per line).

## Layer cache

With `cache: true` a build reuses the layers of the last image published under the same tag, and of `cache_branch`. The cache is part of the published image, so there is no additional tag. Layers of stages that are not in the final image are always rebuilt.

A cached `apt-get` layer would never be updated. The workflow therefore sets the `APT_CACHE_BUST` build argument to the current week. Declare it before the `RUN` that installs the packages, so they are renewed every week:

```dockerfile
ARG APT_CACHE_BUST=
RUN apt-get update && apt-get install -y ...
```

## Migration from the action (v0.x)

The v0.x tags still work. To migrate, replace the job that has the `husarion-ci/ros-docker-img-action@v0.x` step with a job that `uses` the workflow, and move `dockerhub_username`, `dockerhub_token` and `secrets` (now `build_secrets`) to `secrets:`. The other inputs keep their names. The default `ros_distro` is now `jazzy`.
