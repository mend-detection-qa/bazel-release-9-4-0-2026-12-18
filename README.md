# module-extension-graph-mutations

Catalog pattern: `module-extension-graph-mutations` (edge-cases.md),
combined with `bzlmod-dev-dependency` and the Bucket C limitation
from `bzlmod-not-in-install-tool`. Triggered by Bazel 9.4.0
(2026-12-18), categories manifest_format and tree_command.

## Feature exercised

A Bzlmod root module with several BCR `bazel_dep` entries, one
`dev_dependency`, and a `rules_jvm_external` `maven` module
extension whose `maven.install` tag adds repositories (Maven
artifacts) that are NOT declared as `bazel_dep` entries.

## Probe metadata

- pm: bzlmod
- pattern: module-extension-graph-mutations
- bazel_mode: bzlmod (no WORKSPACE file)
- pm_version_under_test: bazel 9.4.0 (`.bazelversion`)
- root module: `probe_extension_graph` 0.1.0

## Expected dependency tree

Direct `bazel_dep` modules (all source = BCR registry):

| Module             | Version | Group |
|--------------------|---------|-------|
| bazel_skylib       | 1.7.1   | prod  |
| platforms          | 0.0.10  | prod  |
| rules_python       | 1.0.0   | prod  |
| rules_jvm_external | 6.6     | prod  |
| googletest         | 1.15.2  | dev   |

Module extension: `maven` from
`@rules_jvm_external//:extensions.bzl`, `use_repo(maven, "maven")`.
Tag `maven.install` declares these Maven artifacts (extension-
generated, not `bazel_dep`):

- `com.google.guava:guava:33.3.1-jre`
- `org.apache.commons:commons-lang3:3.17.0`

Transitive modules are whatever the BCR module files of the five
deps above require (MVS may raise versions above the direct
minimums). Transitive versions are intentionally not pinned here;
the tree-builder must decide how to represent them.

## Mend limitation and expectations

- Resolver knowledge (`bazel.md`, WORKSPACE only: manifest files
  `WORKSPACE` / `WORKSPACE.bazel`, no lock files, no mention of
  `MODULE.bazel`) does not document bzlmod. This is an exploratory
  probe: Mend may not detect `MODULE.bazel` at all. There is no
  WORKSPACE file here, so a WORKSPACE-only resolver should find
  nothing.
- Static reading of `MODULE.bazel` misses the two Maven artifacts
  (added only by the extension at load time).
- The `googletest` dev dependency should be classified `dev`.

## Mend config

Bucket C (bazel-bzlmod is NOT in the install-tool list).
`scanSettings.versioning` cannot pin Bazel, so no `.whitesource`
is emitted. The Bazel version is recorded only in `.bazelversion`.
The probe is not reproducible if the host Bazel differs from
9.4.0. No `whitesource.config` is shipped; if one is added later,
`bazel.resolveDependencies` / `bazel.runPreStep` are the relevant
UA properties.

## --inject_module (not used)

Per the Bazel 9.4.0 release notes: "The new
`--inject_module={module name}={path}` flag adds a module from a
local path as a dependency of the root module, without editing
`MODULE.bazel`." That is the only semantics relied on here.

No `.bazelrc` is shipped. An injected module is invisible to
`MODULE.bazel` and would need a local path directory, so adding it
would change the graph without any manifest signal. Use a paired
probe if that behaviour needs coverage. No further behavior
(interaction with extensions, lockfile content) is assumed.

## MODULE.bazel.lock (omitted)

Not emitted. This is not a lockfile-specific pattern, and a hand-
written lockfile would need real registry file hashes and
extension state for Bazel 9.4.0, which cannot be produced without
running Bazel or fetching from the registry. Because of this,
`validate_lockfile.py` was not run. Mend resolves from
`MODULE.bazel` (and any lockfile Bazel generates on first build).

## Unverified assumptions

BCR availability of the pinned versions and rules_jvm_external 6.6
compatibility with Bazel 9.4.0 were not checked (no registry
access or Bazel runs allowed).
