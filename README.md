# my-veryl

Temporary, reproducible fixes for the upstream Veryl compiler. This repository
owns compiler recipes, patches, minimal regressions and upstream issue tracking.
It does not own hardware libraries, project flows, IP-resource packaging,
technology configuration or generated design snapshots.

## Use

```sh
bash veryl.sh --toolchain upstream-6e3ab8ad --version
bin_dir=$(bash veryl.sh --toolchain upstream-6e3ab8ad --print-bin-dir)
node --test tests/installer.test.mjs
node tests/compiler-regressions.mjs "$bin_dir/veryl" .run/compiler-regressions
```

The unpatched recipe pins upstream commit `6e3ab8ad` and its standard library.
It uses Rust 1.97.0, locked Cargo dependencies and the `release-verylup` build
profile. The regression runner requires a new output directory and checks the
expected tests on both CC and Cranelift. See [upstream fixes](UPSTREAM.md#unpatched-compiler-6e3ab8ad).

Earlier pins remain available to projects reproducing an older build.
The `0.22.1-generic-wide` and `0.22.1-generic-wide-struct` recipes use
upstream 0.22.1 at `8521c8c21e495916ca33648ddab746320953e11d`; the
second also carries the struct member-width fix.

Library development with a root Git dependency override and a transitive
reference needs the additional `0.22.1-generic-wide-struct-override` recipe:

```sh
export PATH="$(bash veryl.sh --toolchain 0.22.1-generic-wide-struct-override --print-bin-dir):$PATH"
```

It fixes repository identity for that native dependency graph. The original two
recipes remain unchanged for independently pinned consumers. No project is
automatically upgraded. See [the fix and qualification](DEPENDENCY-OVERRIDE.md).

For testing the post-release upstream commit, select `upstream-75c47070`
(unpatched diagnostic baseline, **known failing**) or
`upstream-75c47070-generic-struct` (opt-in repaired candidate).
[Candidate comparison and reproduction](CANDIDATE-75c47070.md) explains why
two patches are still needed. These are not new names for the release recipes.

For the post-v0.23.0 compiler with upstream nested module argument resolution,
select `upstream-7e5c4e61-generic-struct`. It uses the official standard
library at the pinned upstream revision. See [the three compiler regressions
and upstream fixes](UPSTREAM.md#compiler-candidate-7e5c4e61).

The launcher verifies source and ordered patch hashes, builds with zero patch
fuzz, serializes installation, records provenance and verifies cached executable
bytes. `MY_VERYL_CACHE_DIR` selects a compiler cache; the default is `.run/tools`
inside this checkout. `VERYL_BUILD_JOBS` defaults to four. Existing verified
installations can be reused by selecting their cache; this is not a fresh build.
No system/user installation, project manifest or simulator option is overwritten.

Build prerequisites: Linux x86_64, Bash, curl, tar, patch, coreutils, flock,
C compiler/linker and rustup with Rust 1.97.0. Proxy configuration belongs to
the caller's environment. Compiler artifacts stay ignored and are not design
snapshots. Consumers pin a repository commit, choose their recipe and own their
downstream qualification.

## Consuming registered packages

With `upstream-6e3ab8ad`, `veryl publish` records a package version and its
source revision in `Veryl.pub`. Push that file to the package repository's
default branch. `veryl register` lists the project for discovery. A consumer
still specifies its source in `Veryl.toml`, even for a listed release.
[Publishing and registration](https://doc.veryl-lang.org/book/06_development_environment/03_publish_project.html)

```toml
[dependencies]
my_common_cell = { github = "shady831213/my-veryl-cells", version = "=0.4.0" }
```

Commit the consumer's `Veryl.lock` to pin the resolved revisions. To recheck
support after a compiler upgrade, try a version-only dependency in a scratch
project and run `veryl metadata --format json --format-version 2`. This pin
rejects both the version-only form and a dependency table with a `registry`
key. The example above resolves the named package from the repository.
[Dependency syntax](https://doc.veryl-lang.org/book/06_development_environment/02_dependencies.html)

## Stable SystemVerilog integration names

Give the integration boundary a concrete, non-generic Veryl module. For a
project named `bridge`, `pub module Top` emits `bridge_Top` by default. A named
instance such as `u_lane` inside it can select a generic implementation. Connect
external tools to the top and use authored instance paths for RTL probes.

| Build setting | Effect on emitted names |
| --- | --- |
| Default | The top keeps its project prefix. Generic implementations have specialization-specific names. |
| `hashed_mangled_name = true` | Generic arguments are represented by a hash. The concrete top and its instance name stay the same. |
| `omit_project_prefix = true` | The top becomes `Top`. The setting also affects other declarations in the project, so check for name collisions at integration. |

Keep configuration in `[properties]` and read it with `$prop::` in the RTL.
When variants require different physical ports, use `[build].sources` to select
one authored top with the agreed name. Consume the file list from `veryl build`
directly. This keeps the SystemVerilog declarations, their uses and source maps
consistent without a rename script. Recheck any tool binding to an internal
specialization when changing the compiler, generic arguments or naming options.
[Build options](https://doc.veryl-lang.org/book/06_development_environment/01_project_configuration/01_build.html) ·
[Project properties](https://doc.veryl-lang.org/book/05_language_reference/20_project_property.html)

## Regression and retirement

Regressions are ordinary Veryl projects. Run `veryl test` from each project with
the chosen compiler on PATH and `VERYL_DUT_REUSE=0`. The `basic` project is shared;
`generic-width` and `wide-array` preserve the two compiler-fix reproducers.
On the frozen 0.22.1 recipes, `struct-member-width` requires the struct fix.
The unpatched `upstream-6e3ab8ad` recipe includes that fix upstream.
Additional patch regressions are retained in the patches themselves.
See [provenance](PROVENANCE.md) and [upstream status](UPSTREAM.md).

When an official release contains the needed fixes and passes the minimal and
downstream gates, consumers switch to official tooling and remove this dependency.
The repository can then be archived. Do not add general RTL-flow responsibilities
that would prevent retirement. Reusable cells live in
[my-veryl-cells](https://github.com/shady831213/my-veryl-cells).

Original project-authored material is MIT OR Apache-2.0; retain the upstream
Veryl licenses for patch context and compiler source. No compiler source tree,
private RTL, vendor library or license-server configuration is included.

Extraction checks on 2026-11-16: six installer tests passed. Both recipes passed
the two basic tests plus one generic-width and one wide-array test on requested
CC and Cranelift, with backend validation enabled. The member-width case failed
its actual neighbor-field assertion on each older-recipe run and passed on each
three-patch run. No analysis failure or zero-test selection counted as evidence.
These runs reused checksummed compiler artifacts; no new cold-build claim.
