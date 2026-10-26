# setup-fedora-toolchain

A composite GitHub Action for jobs that run in a Fedora container. It installs a package list with
`dnf` from a cached package store, then sets up `ccache` as CMake's compiler launcher with its own
cache.

Container jobs start from a clean image, so every job pays for dnf metadata and package downloads
before it can build anything. This action saves those downloads between runs. It runs **before**
`actions/checkout`, so it can also install `git` and the checkout gets a real repository.

## Usage

```yaml
jobs:
  build:
    runs-on: ubuntu-24.04
    container: fedora:44
    steps:
      - uses: MatthewBeshay/setup-fedora-toolchain@v1
        with:
          packages: clang cmake git ninja-build
      - uses: actions/checkout@v4
      - run: cmake --preset release && cmake --build --preset release
      - run: ccache --show-stats
```

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `packages` | (required) | Space-separated dnf packages |
| `cache-key` | the job id | Prefix that keeps this job's caches apart from other jobs' |
| `ccache` | `true` | Install ccache and set `CMAKE_C_COMPILER_LAUNCHER` and `CMAKE_CXX_COMPILER_LAUNCHER` |
| `ccache-max-size` | `500M` | ccache size limit |

## How the caches are keyed

- **Packages** (`/var/cache/libdnf5`): one cache per job, Fedora release and package set, renewed
  each ISO week.
  - Within a week, runs install from the cached metadata and RPMs without downloading.
  - The first run of a new week starts from the previous week's cache and saves a fresh one.
  - If a cached package has left the mirrors, the install is retried with refreshed metadata.
- **ccache** (`/var/cache/ccache`): one cache per job and commit. A new commit restores the newest
  cache for the job and saves its own at the end.

## Limits

- Fedora container jobs only, running as root, which is the default for `container:` jobs.
- Within a week, package versions are those of the week's first run. Security updates arrive with
  the next week's cache, or immediately if you change the package list.
- ccache does not cache `clang-tidy` runs, only the compile beside them.

## Licence

MIT
