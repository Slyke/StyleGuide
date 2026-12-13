# Deployment Guide

Use this guide for services that need repeatable image publishing, traceable runtime logs, health responses, and rollback-friendly tags. The pattern is intentionally generic so it can be copied into any deployable service without depending on a specific source repository staying around.

## Deployment Contract

- Keep the application version in project metadata, such as `package.json` `version`, a language manifest, or an explicit release file.
- Capture build metadata when building the image and make it available to the application at startup.
- Include at least:
  - `version`: the release or package version.
  - `buildHash`: the Git commit hash for the built source.
- Load the generated build metadata on startup from the runtime image.
- Emit a startup log entry that includes `version` and `buildHash` before the service starts handling normal work.
- Expose `/livez` for process liveness and `/readyz` for traffic readiness. Do not add a redundant `/healthz` alias unless a platform integration explicitly requires it.
- `/livez` must be cheap and dependency-free. `/readyz` owns database, cache, upstream, and other required dependency checks.
- Both probes should return `ok`, service identity, `version`, `buildHash` or equivalent commit hash metadata, and the call's correlation ID.
- Include available runtime metadata once in startup diagnostics.
- Configure logging sinks and gates so the startup diagnostics event is actually emitted to the intended outputs.
- Docker Compose application services should load a repository-root `.env` when it exists and should still start when it does not.
- Follow the [network transport contract](./configuration.md#network-transport) for configurable MQTT TLS, broker trust anchors, and HTTPS certificate provisioning.
- Keep `.env` out of Git and the Docker build context; never copy it in a Dockerfile.
- Keep secrets out of startup diagnostics and health responses. Log only booleans such as `apiTokenConfigured`, not secret values.
- Tag pushed images with the release version and the release version plus Git hash. Promote a verified stable release to `latest` explicitly.

## Versioning

Use one canonical application version and keep it aligned across the package metadata, release tag, image tags, and deployment manifest.

- Prefer SemVer, such as `0.4.2` in package metadata.
- Prefer Git release tags with a stable prefix, such as `v0.4.2`, when the registry or release tooling expects a visible release marker.
- Build from a clean working tree for releases. Uncommitted files make the commit hash less useful for rollback and audit.
- Create the release tag on the exact commit that is built.
- Use a short Git hash length that is long enough to be useful in registries. Twelve characters is a practical default: `git rev-parse --short=12 HEAD`.
- Do not force-move a version tag after it has been deployed. Create a new version instead.

Use the [image publishing prototype](#image-publishing) to check the release version and Git commit before building or publishing.

## Build Metadata

Pass the validated release version and Git hash as build arguments. The Dockerfile patterns expose them as `APP_VERSION` and `APP_BUILD_HASH` in the final image. Projects that use a build-info file can generate it from the same inputs. The final image needs only the metadata values.

Recommended JSON shape:

```json
{
  "version": "0.4.2",
  "buildHash": "abc1234def56"
}
```

A robust build-info generator should:

- Use the validated `BUILD_VERSION` and `BUILD_HASH` when supplied.
- For local development outside `build.sh`, use project metadata when `BUILD_VERSION` is absent. Release scripts always require an explicit version.
- Resolve the Git directory even when `.git` is a file that points at a worktree gitdir.
- Handle detached HEAD by reading the commit directly from `.git/HEAD`.
- Handle normal branches by following the ref named in `.git/HEAD`.
- Handle packed refs when the branch ref is stored in `packed-refs`.
- Use `unknown` for a local build when source revision information is unavailable.
- Write deterministic JSON with a trailing newline.

For Node projects, the final write should be equivalent to:

```js
const buildInfo = {
  version,
  buildHash
};

writeFileSync(outputPath, JSON.stringify(buildInfo, null, 2) + "\n", "utf8");
```

Use the same field names everywhere: startup logs, health endpoints, deployment annotations, and release notes should all say `version` and `buildHash`.

## Dockerfile Pattern

Use the example that fits the deployable artifact. Adjust dependency installation, build stages, and entry points for the project's layout. The [publishing script](#image-publishing) supplies the six build arguments. Declare them in the final stage so the application can read the corresponding `APP_*` values at runtime. Redeclare any arguments a separate build stage also needs.

### Node.js

Use the [Node.js 26.13.1 LTS image](https://hub.docker.com/_/node/tags?name=26.13.1-bookworm-slim). For SvelteKit or npm workspaces, adapt the dependency and build steps to the files and output the service needs.

```Dockerfile
FROM node:26.13.1-bookworm-slim

WORKDIR /app
ENV NODE_ENV=production

COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src ./src

ARG BUILD_HASH=unknown
ARG BUILD_VERSION=dev
ARG BUILD_DATE=unknown
ARG GIT_SHA=unknown
ARG GIT_DIRTY=false
ARG CI_RUN_ID=local

ENV APP_BUILD_HASH="${BUILD_HASH}" \
    APP_VERSION="${BUILD_VERSION}" \
    APP_BUILD_DATE="${BUILD_DATE}" \
    APP_GIT_SHA="${GIT_SHA}" \
    APP_GIT_DIRTY="${GIT_DIRTY}" \
    APP_CI_RUN_ID="${CI_RUN_ID}"

CMD ["node", "src/index.js"]
```

### Rust

Build the selected binary with the [Rust 1.100.0 image](https://hub.docker.com/_/rust/tags?name=1.100.0-bookworm). Keep the build and runtime stages on compatible Linux bases and install any runtime libraries the binary needs.

```Dockerfile
FROM rust:1.100.0-bookworm AS build

WORKDIR /workspace
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --locked --release --bin your-service

FROM debian:bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /workspace/target/release/your-service /usr/local/bin/your-service

ARG BUILD_HASH=unknown
ARG BUILD_VERSION=dev
ARG BUILD_DATE=unknown
ARG GIT_SHA=unknown
ARG GIT_DIRTY=false
ARG CI_RUN_ID=local

ENV APP_BUILD_HASH="${BUILD_HASH}" \
    APP_VERSION="${BUILD_VERSION}" \
    APP_BUILD_DATE="${BUILD_DATE}" \
    APP_GIT_SHA="${GIT_SHA}" \
    APP_GIT_DIRTY="${GIT_DIRTY}" \
    APP_CI_RUN_ID="${CI_RUN_ID}"

CMD ["your-service"]
```

## Docker Compose Environment Files

Follow the optional Compose `.env` pattern in [`configuration.md`](./configuration.md). This belongs in `compose.yml` or `docker-compose.yml`, not in a Dockerfile. Compose must inject the variables into the application service because its automatic `.env` lookup for YAML interpolation alone does not guarantee that arbitrary variables are present inside the container.

## Runtime Build Info Loader

Load build metadata once and reuse it for startup logs, health endpoints, and diagnostics. For Node, the example supports an optional build-info file, then falls back to the image environment and local defaults.

```js
const fs = require('fs');
const path = require('path');
const { version: packageVersion } = require('../package.json');

let cachedBuildInfo = null;

const parseBuildInfo = ({ value }) => {
  const version = typeof value?.version === 'string' ? value.version.trim() : '';
  const buildHash = typeof value?.buildHash === 'string' ? value.buildHash.trim() : '';
  return version && buildHash ? { version, buildHash } : null;
};

const getBuildInfo = () => {
  if (cachedBuildInfo) return cachedBuildInfo;

  const candidatePaths = [
    process.env.BUILD_INFO_PATH,
    path.join(__dirname, '..', 'build-info.json'),
    path.join(process.cwd(), 'build-info.json')
  ].filter(Boolean);

  for (const filePath of candidatePaths) {
    try {
      const parsed = JSON.parse(fs.readFileSync(filePath, 'utf8'));
      const buildInfo = parseBuildInfo({ value: parsed });
      if (buildInfo) {
        cachedBuildInfo = buildInfo;
        return cachedBuildInfo;
      }
    } catch {
      continue;
    }
  }

  cachedBuildInfo = {
    version: process.env.APP_VERSION?.trim() || packageVersion,
    buildHash: process.env.APP_BUILD_HASH?.trim() || process.env.BUILD_HASH || 'unknown'
  };
  return cachedBuildInfo;
};
```

In Rust, read `APP_VERSION` and `APP_BUILD_HASH` with `std::env::var`. Use `env!("CARGO_PKG_VERSION")` and `unknown` as local fallbacks when the variables are absent.

## Startup Logging

Every deployable service should log the loaded build metadata during startup. Put this log before the service reports readiness or begins normal processing.

Set `LOG_RUNTIME_ENABLED=true` or set `logging.runtime.enabled` to `true` to attach `runtime` metadata to every entry from the shared logger. Pass the same logging settings used to initialize the logger to this startup helper. When enrichment is disabled, the helper includes the available [runtime fields](./logging/logging.md#runtime-metadata) in `context.runtime` for the startup event.

```js
const { resolveRuntimeMetadata } = require('./logger');

const logStartupDiagnostics = ({ logger, buildInfo, config }) => {
  const context = {
    version: buildInfo.version,
    buildHash: buildInfo.buildHash,
    nodeVersion: process.version,
    platform: process.platform,
    arch: process.arch,
    pid: process.pid,
    host: config.host,
    port: config.port,
    configPath: config.configPath,
    apiTokenConfigured: Boolean(config.apiToken)
  };

  const { enabled, metadata } = resolveRuntimeMetadata({ logging: config.logging });
  if (!enabled && metadata) {
    context.runtime = metadata;
  }

  logger.generateLog({
    level: "info",
    caller: "index::main",
    loggerKey: "SERVICE_BOOT_DIAGNOSTICS",
    message: "Service boot diagnostics.",
    context
  });
};
```

Include useful non-secret runtime and configuration diagnostics, such as config paths, port, hostname, feature flags, and whether required secrets are configured. Never log tokens, API keys, passwords, connection strings, or request bodies as part of boot diagnostics.

## Logging Sinks And Gates

The startup diagnostics log is only useful if it reaches the right sink. Configure the logger so `SERVICE_BOOT_DIAGNOSTICS` is not filtered out.

For deployments where a collector reads stdout, prefer JSON console output and enable `info` logs:

```env
LOG_CONSOLE_ENABLED=true
LOG_CONSOLE_FORMAT=json
LOG_CONSOLE_LEVELS=info,warn,error
LOG_RUNTIME_ENABLED=true
```

When using file, HTTP, or syslog forwarding, make sure the sink is enabled and its level filter includes `info`, or add an explicit gate for the startup diagnostics event:

```js
settings.logging.gates.SERVICE_BOOT_DIAGNOSTICS = {
  level: "info",
  console: true,
  file: true,
  http: true,
  syslog: true
};
```

Only enable sinks that the deployment actually uses. For example, a Kubernetes cluster that collects container stdout may only need the console sink. A platform that forwards to a SIEM may need the HTTP or syslog sink too.

### Kubernetes example

Use the [Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/) to populate the same runtime variables from the pod. Set `RUNTIME_DEPLOYMENT` from the deployment template.

```yaml
env:
  - name: LOG_RUNTIME_ENABLED
    value: "true"
  - name: RUNTIME_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: RUNTIME_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
  - name: RUNTIME_IP
    valueFrom:
      fieldRef:
        fieldPath: status.podIP
  - name: RUNTIME_IPS
    valueFrom:
      fieldRef:
        fieldPath: status.podIPs
  - name: RUNTIME_NODE
    valueFrom:
      fieldRef:
        fieldPath: spec.nodeName
  - name: RUNTIME_DEPLOYMENT
    value: "your-deployment-name"
```

## Probe Endpoints

Use exactly two probes unless an external platform imposes another path:

- `GET /livez` confirms only that the process and HTTP listener can answer. It must not call databases, caches, APIs, queues, DNS, certificate services, or other dependencies. A successful handler returns HTTP 200.
- `GET /readyz` determines whether the instance should receive traffic. It checks every dependency required to serve normal requests and returns HTTP 500 when any required check fails.

Do not make liveness fail for an external outage. Restarting a healthy process cannot repair PostgreSQL, Redis, or another service; readiness should remove the instance from traffic while it recovers.

The compact liveness shape is:

```json
{
  "ok": true,
  "probe": "liveness",
  "service": "example-api",
  "version": "0.4.2",
  "buildHash": "abc1234def56",
  "correlation_id": "0198f3f5-d9af-7a5b-8f1c-fcb2d40c8241"
}
```

Readiness may add a `checks` object with boolean status, a short description, and bounded latency for each dependency. Keep it operationally useful but publicly safe. Do not expose configuration revisions, record counts, key counts, key IDs, tenant names, topology, full error messages, connection strings, or other internals. Put detailed runtime state behind an authenticated administrator status endpoint.

Use the same build-info loader as startup diagnostics. Each call gets one correlation ID. A browser-facing frontend proxy should generate it and forward it to the API; a directly exposed API should accept a valid configured format and generate one when absent or malformed. Return the same ID in `x-correlation-id` and, for application-owned JSON, `correlation_id`. Do not introduce a second request-ID alias unless the system has a distinct, documented semantic need for it.

## Image Publishing

### Generate a project-specific `build.sh`

This prototype guides an LLM writing a project's `build.sh`. First inspect the repository's manifests, build commands, Dockerfiles and release artifacts. Keep the generated script small. Include only the tools and steps the project uses. Skip automatic project detection and generic orchestration.

- **Single project.** Write one self-contained script. A Node.js service or Svelte app may ship one image. A Tauri app may need only its own bundling and publishing commands. Omit registry and image logic for projects that do not publish images.
- **Monorepo only.** Give each independently built component a portable, self-contained `build.sh` that runs directly from any working directory. You should be able to copy it into another project and adjust its settings without bringing along a parent script or shared build helpers. Use the component's own build context, manifest checks and image name.
- **Monorepo root.** Have the root `build.sh` invoke each selected component's `build.sh`. Pass the same resolved `--version` to components released together. Build the monolith at the root only if the project ships one. Use distinct image names for each component and the monolith. Collect confirmed pushes across the whole run for one final summary.

Start each script with a short troubleshooting comment after the shebang. Name the files and commands that help someone correct a version mismatch, build failure or registry login problem. Group editable defaults near the top as commented, generic fallbacks. Keep private domains and account names out of committed scripts and examples.

### Configuration and version

Use only the repository-root `.env` for file-based settings. Locate it from the script's own directory, including when running a component directly. Load it if present and allow the calling environment and script defaults to supply missing settings. Source only trusted, shell-compatible assignments. Add `.env` to `.gitignore` and to the active ignore file for each build context, including any [Dockerfile-specific `.dockerignore`](https://docs.docker.com/build/concepts/context/#dockerignore-files) or [Podman `.containerignore`](https://docs.podman.io/en/latest/markdown/podman-build.1.html#files).

A single-image project's `.env.example` can use these placeholders.

```env
BUILD_REGISTRY=docker.io
BUILD_USERNAME=your-team
BUILD_APP_NAME=your-service
BUILDER_BIN=podman
# BUILD_VERSION=v0.4.2
# MIRROR_DOMAIN=mirror.example.com
# PUSH_TAGS="beta preview"
```

Require an explicit release version for every `build.sh` invocation. Resolve it in order from `--version TAG`, the caller's `BUILD_VERSION`, then `BUILD_VERSION` in `.env`. Fail before building, tagging or publishing if it is missing. Never infer it from a manifest, Git tag or previous image. Either command below builds and publishes the example image.

```sh
./build.sh --version v0.4.2
BUILD_VERSION=v0.4.2 ./build.sh
```

Use manifests only to validate the supplied version. Check the files that own this release and fail on a missing file, parse error, absent version or mismatch. Ignore an optional leading `v` for comparison and preserve the supplied version in image tags. If a version contains characters such as `+`, apply the project's registry convention before tagging.

- For Node.js or Svelte, check the relevant `package.json` files, including workspace packages released together.
- For Rust, use [`cargo metadata --no-deps --format-version 1`](https://doc.rust-lang.org/cargo/commands/cargo-metadata.html) to resolve workspace inheritance and select the package being released.
- For Tauri, check the [effective app version](https://v2.tauri.app/reference/config/#version). Check multiple stacks only when they share a release version.

### Publishing behavior

- Set `BUILD_REGISTRY` to the primary registry host, with an optional port. Publish to `BUILD_REGISTRY/BUILD_USERNAME/BUILD_APP_NAME`. An optional, distinct `MIRROR_DOMAIN` receives the same tags. Keep the mirror hostname on the publishing host and exclude publishing-only settings from runtime containers when sharing `.env` with Compose.
- Publish the version and version-plus-commit tags, plus any space-separated aliases in `PUSH_TAGS`. Reject `latest` as a release version. Moving `:latest` requires an explicit `PUSH_TAGS=latest` on a verified stable `MAJOR.MINOR.PATCH` release with an optional leading `v`. Keep the guard comment in generated scripts.
- Validate shared release inputs before starting. If a build fails, skip that image and any dependent work. Continue independent components. During publishing, log each failed tag, push or cleanup and continue with the remaining tags, registries and components. Handle child exit codes explicitly so a failed component cannot terminate the root loop early.
- Record each successful push immediately, even if removing its temporary mirror tag later fails. Finish with a single list of successful `registry/namespace/image:tag` references or say that none were published. A component run directly prints its own summary. For a monorepo, have children append confirmed references to a per-run results file so the root can include pushes from partially failed components. Exit nonzero after the summary if any operation failed.

### Single-image prototype

This example builds one Node.js image. Replace the manifest check and build command with the project's own steps. Keep the version, registry and reporting behavior for each image it publishes.

```bash
#!/usr/bin/env bash
# Check --version or BUILD_VERSION against package.json if validation fails.
# For build or push errors, check ./Dockerfile and your login to each registry.
set -euo pipefail

# Optional local defaults. Uncomment and edit only the settings you need.
# BUILD_REGISTRY=${BUILD_REGISTRY:-docker.io}
# BUILD_USERNAME=${BUILD_USERNAME:-your-team}
# BUILD_APP_NAME=${BUILD_APP_NAME:-your-service}
# MIRROR_DOMAIN=${MIRROR_DOMAIN-mirror.example.com}
# PUSH_TAGS=${PUSH_TAGS-beta}
BUILDER_BIN=${BUILDER_BIN:-podman}

fail() {
  printf '%s\n' "$*" >&2
  exit 1
}

cd -- "$(dirname -- "${BASH_SOURCE[0]}")"
root=$(git rev-parse --show-toplevel)
caller_version=${BUILD_VERSION:-}
if [[ -f $root/.env ]]; then
  source "$root/.env"
fi
# Keep the mirror hostname in the publishing shell.
export -n MIRROR_DOMAIN

if (( $# == 2 )) && [[ $1 == --version ]]; then
  BUILD_VERSION=$2
elif (( $# == 1 )) && [[ $1 == --version=* ]]; then
  BUILD_VERSION=${1#*=}
elif (( $# )); then
  fail 'Usage: ./build.sh [--version TAG]'
else
  BUILD_VERSION=${caller_version:-${BUILD_VERSION:-}}
fi
[[ -n $BUILD_VERSION ]] || fail 'Pass --version TAG or set BUILD_VERSION.'
: "${BUILD_REGISTRY:?Set BUILD_REGISTRY in .env or the environment}"
: "${BUILD_USERNAME:?Set BUILD_USERNAME in .env or the environment}"
: "${BUILD_APP_NAME:?Set BUILD_APP_NAME in .env or the environment}"

# Reject the literal value latest so :latest requires an explicit PUSH_TAGS=latest on a stable release.
[[ $BUILD_VERSION != latest ]] || fail 'Use a release version for BUILD_VERSION'
tag_pattern='^[A-Za-z0-9_][A-Za-z0-9_.-]{0,127}$'
[[ $BUILD_VERSION =~ $tag_pattern ]] || fail "Invalid release version: $BUILD_VERSION"

# Replace this package.json check with the checks for the selected release.
actual=$(node -p 'const {version} = require("./package.json"); typeof version === "string" ? version : ""')
[[ -n ${actual#v} && ${actual#v} == "${BUILD_VERSION#v}" ]] \
  || fail "package.json reports '${actual:-<missing>}', expected '$BUILD_VERSION'"

GIT_SHA=$(git rev-parse --verify HEAD)
release_ref="refs/tags/$BUILD_VERSION"
if git show-ref --verify --quiet "$release_ref"; then
  [[ $(git rev-parse --verify "$release_ref^{commit}") == "$GIT_SHA" ]] \
    || fail "Release tag $BUILD_VERSION points to a different commit"
fi
BUILD_HASH=$(git rev-parse --short=12 "$GIT_SHA")
BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
CI_RUN_ID=${BUILD_CI_RUN_ID:-${CI_RUN_ID:-local}}
status=$(git status --porcelain)
GIT_DIRTY=false
if [[ -n $status ]]; then
  GIT_DIRTY=true
fi

# Adapt the Dockerfile, build context, and targets to the project.
commit_tag="$BUILD_VERSION-$BUILD_HASH"
[[ $commit_tag =~ $tag_pattern ]] || fail "Invalid commit tag: $commit_tag"
read -r -a custom_tags <<< "${PUSH_TAGS:-}"
for tag in "${custom_tags[@]}"; do
  [[ $tag =~ $tag_pattern ]] || fail "Invalid push tag: $tag"
  if [[ $tag == latest && ! $BUILD_VERSION =~ ^v?[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
    fail 'Publishing latest requires a stable release version'
  fi
done
tags=("$commit_tag" "$BUILD_VERSION" "${custom_tags[@]}")

image="$BUILD_APP_NAME:$commit_tag"
"$BUILDER_BIN" build \
    --build-arg BUILD_HASH="$BUILD_HASH" \
    --build-arg BUILD_VERSION="$BUILD_VERSION" \
    --build-arg BUILD_DATE="$BUILD_DATE" \
    --build-arg GIT_SHA="$GIT_SHA" \
    --build-arg GIT_DIRTY="$GIT_DIRTY" \
    --build-arg CI_RUN_ID="$CI_RUN_ID" \
    --label "org.opencontainers.image.title=$BUILD_APP_NAME" \
    --label "org.opencontainers.image.revision=$GIT_SHA" \
    --label "org.opencontainers.image.version=$BUILD_VERSION" \
    --label "org.opencontainers.image.created=$BUILD_DATE" \
    --label "build.git.dirty=$GIT_DIRTY" \
    --label "build.ci.run-id=$CI_RUN_ID" \
    -t "$image" -f ./Dockerfile .

registries=("$BUILD_REGISTRY")
if [[ -n ${MIRROR_DOMAIN:-} && $MIRROR_DOMAIN != "$BUILD_REGISTRY" ]]; then
  registries+=("$MIRROR_DOMAIN")
fi

published=()
publish_status=0
record_failure() {
  publish_status=$1
  printf '%s (exit %d)\n' "$2" "$1" >&2
}

for registry in "${registries[@]}"; do
  for tag in "${tags[@]}"; do
    ref="$registry/$BUILD_USERNAME/$BUILD_APP_NAME:$tag"
    "$BUILDER_BIN" tag "$image" "$ref" || {
      record_failure "$?" "Failed to tag $ref"
      continue
    }
    if "$BUILDER_BIN" push "$ref"; then
      published+=("$ref")
    else
      record_failure "$?" "Failed to push $ref"
    fi
    if [[ $registry != "$BUILD_REGISTRY" ]]; then
      "$BUILDER_BIN" image rm "$ref" >/dev/null \
        || record_failure "$?" "Failed to remove temporary mirror tag $ref"
    fi
  done
done

if (( ${#published[@]} )); then
  printf '\nPublished image tags\n'
  printf '  %s\n' "${published[@]}" | LC_ALL=C sort -u
else
  printf '\nNo image tags were published.\n'
fi
exit "$publish_status"
```

The script removes each temporary local mirror tag after its push attempt. A host that pulls directly from the mirror can show that registry address in its local image references. Inspect the image config, history, and layers to check the published content. [Docker image inspection fields](https://github.com/moby/moby/blob/master/api/types/image/image_inspect.go)

If the release uses a Git tag, verify that any existing tag points to `GIT_SHA` before building. Create and push a missing tag for that commit at the step owned by the project's release workflow. Use a new version for a build that replaces one already deployed.

## Deploying an Image

Deploy the commit-specific `BUILD_VERSION-BUILD_HASH` image tag for precise rollbacks. In Kubernetes, you can also expose that version and hash through labels and annotations.

```yaml
metadata:
  labels:
    app.kubernetes.io/version: v0.4.2
  annotations:
    app.example.com/buildHash: abc1234def56
spec:
  template:
    spec:
      containers:
        - name: your-service
          image: docker.io/your-team/your-service:v0.4.2-abc1234def56
```

## Verification

Before considering a deployment complete:

- Confirm the container starts successfully.
- Confirm startup logs include `version` and `buildHash`.
- Confirm runtime metadata appears once in startup logs when `RUNTIME_*` values are supplied.
- Confirm logging sinks or gates emit `SERVICE_BOOT_DIAGNOSTICS` to the outputs required by the deployment.
- Confirm `/livez` succeeds without making dependency calls and includes service identity, `ok`, `version`, `buildHash`, and correlation metadata.
- Confirm `/readyz` checks every required dependency, returns HTTP 500 for a failed required check, and does not expose sensitive runtime details.
- Confirm liveness remains HTTP 200 during a simulated external dependency outage while readiness becomes HTTP 500.
- Run `build.sh` from another directory with and without the root `.env`. Verify that `--version` overrides the caller's `BUILD_VERSION`, which overrides the file. Missing or mismatched versions must stop the build before any image operations.
- Use a test registry other than Docker Hub. Check the version, commit and requested alias tags on the primary and optional mirror. Verify that `latest` moves only when requested for a stable release.
- Simulate failures while tagging, pushing and removing a mirror tag. Verify that later tags and destinations are attempted, the summary lists only successful pushes, and the exit code is nonzero. Test the case where no push succeeds.
- For monorepos, run a component alone and through the root. Verify that later independent components still run after a failure, that any monolith builds once, and that the root summary includes all successful pushes.
- Check that the mirror hostname stays out of the running container's environment and the image config, history, and layers. Verify that the publishing host has removed its temporary mirror tags.
