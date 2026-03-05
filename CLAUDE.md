# CLAUDE.md — VSCodium Codebase Guide

This file provides AI assistants with a comprehensive overview of the VSCodium repository: its structure, build system, conventions, and workflows.

## What is VSCodium?

VSCodium is a community-driven distribution of Microsoft's VS Code editor. It is built from the same open-source code but with:
- Telemetry **disabled by default**
- Microsoft branding replaced with VSCodium branding
- Extensions sourced from Open VSX Registry instead of Microsoft's marketplace
- Binaries named `codium` instead of `code`

The repository does **not** contain VS Code source code. Instead, it contains a build system that:
1. Clones the upstream VS Code repository
2. Applies a series of git patches to rebrand and customize it
3. Compiles and packages the result for multiple platforms and architectures

---

## Repository Structure

```
vscodium/
├── .github/workflows/       # CI/CD pipelines (GitHub Actions)
├── build/                   # Platform-specific packaging scripts
│   ├── linux/               # Linux package scripts (deb, rpm, appimage, snap, tar)
│   ├── windows/             # Windows installer scripts (exe, msi)
│   ├── osx/                 # macOS packaging scripts (dmg, zip)
│   └── alpine/              # Alpine Linux scripts
├── dev/                     # Local development build helpers
│   └── build.sh             # Main entry point for local builds
├── docs/                    # User-facing documentation
├── icons/                   # App icons for all platforms
├── patches/                 # Git patches applied to VS Code source
│   ├── *.patch              # Cross-platform patches (applied to all)
│   ├── linux/               # Linux-only patches
│   ├── osx/                 # macOS-only patches
│   ├── windows/             # Windows-only patches
│   ├── alpine/              # Alpine-only patches
│   ├── insider/             # Insider-build-only patches
│   └── user/                # User-supplied custom patches (gitignored)
├── src/                     # Source file overlays copied into the VS Code tree
│   ├── stable/              # Files copied for stable builds
│   └── insider/             # Files copied for insider builds
├── stores/                  # App store metadata (snapcraft, winget)
├── upstream/                # Version tracking JSON files
│   ├── stable.json          # Tracked upstream VS Code stable tag/commit
│   └── insider.json         # Tracked upstream VS Code insider tag/commit
├── utils.sh                 # Shared shell functions (apply_patch, replace, gsed)
├── version.sh               # Generates version strings and checksums
├── build.sh                 # Core build script (compile + package)
├── get_repo.sh              # Clones/checks out upstream VS Code
├── prepare_vscode.sh        # Applies patches and copies src overlays
├── prepare_assets.sh        # Signs and packages build artifacts
├── prepare_src.sh           # Prepares source distributions
├── prepare_checksums.sh     # Generates SHA1/SHA256 checksums
├── build_cli.sh             # Builds the `codium` CLI binary
├── release.sh               # Creates GitHub releases and uploads assets
├── check_tags.sh            # Checks whether a release already exists
├── check_cron_or_pr.sh      # Decides whether to trigger a build
├── update_version.sh        # Updates the versions metadata repository
├── update_upstream.sh       # Updates upstream version tracking files
├── undo_telemetry.sh        # Utility for telemetry operations
├── product.json             # Extension allowlists, API proposals, app metadata
├── npmrc                    # NPM configuration for the build
└── .nvmrc                   # Pinned Node.js version (v22.18.0)
```

---

## Key Environment Variables

These variables control the build. They must be exported before sourcing build scripts.

| Variable | Values | Description |
|---|---|---|
| `VSCODE_QUALITY` | `stable` / `insider` | Which VS Code release channel to build |
| `VSCODE_ARCH` | `x64`, `arm64`, `armhf`, `riscv64`, `loong64`, `ppc64le`, `s390x` | Target CPU architecture |
| `OS_NAME` | `linux`, `osx`, `windows` | Target operating system |
| `SHOULD_BUILD` | `yes` / `no` | Whether to run the compilation step |
| `CI_BUILD` | `yes` / `no` | Set to `no` for local builds; affects packaging step |
| `SHOULD_BUILD_REH` | `yes` / `no` | Build Remote Extension Host (default: yes) |
| `SHOULD_BUILD_REH_WEB` | `yes` / `no` | Build REH Web variant (default: yes) |
| `SKIP_BUILD` | `yes` / `no` | Skip compilation (local dev flag) |
| `SKIP_ASSETS` | `yes` / `no` | Skip packaging step (local dev flag) |
| `SKIP_SOURCE` | `yes` / `no` | Reuse existing cloned VS Code source |
| `VSCODE_LATEST` | `yes` / `no` | Pin to latest upstream VS Code version |
| `APP_NAME` | `VSCodium` | Application display name |
| `BINARY_NAME` | `codium` | CLI binary name |
| `ORG_NAME` | `VSCodium` | Organization name |
| `GH_REPO_PATH` | `VSCodium/vscodium` | GitHub repository path |
| `ASSETS_REPOSITORY` | `VSCodium/vscodium` | Where release assets are uploaded |
| `NODE_OPTIONS` | `--max-old-space-size=8192` | 8GB heap for Node.js compilation |

---

## Build Workflow

### Local Development Build

```bash
# Full build (clone VS Code, patch, compile, skip packaging)
./dev/build.sh

# Build options:
#   -i  Use insider channel
#   -l  Use latest upstream VS Code version
#   -o  Skip compilation (only patch/prepare)
#   -p  Generate packages (default skips packaging)
#   -s  Reuse existing VS Code source (skip clone)

# Example: rebuild without re-cloning source
./dev/build.sh -s

# Example: insider build with packages
./dev/build.sh -i -p
```

### CI/CD Build Sequence (GitHub Actions)

```bash
export SHOULD_BUILD=yes
. get_repo.sh        # Clone and checkout upstream VS Code
. version.sh         # Compute version strings
. prepare_vscode.sh  # Copy src/ overlays, apply patches
. build.sh           # Compile via npm/gulp tasks
. prepare_assets.sh  # Code-sign and package artifacts
. prepare_checksums.sh
. release.sh         # Upload to GitHub releases
```

### Compilation Steps (inside `build.sh`)

```bash
npm run monaco-compile-check
npm run valid-layers-check
npm run gulp compile-build-without-mangling
npm run gulp compile-extension-media
npm run gulp compile-extensions-build
npm run gulp minify-vscode
# Platform-specific:
npm run gulp "vscode-${VSCODE_PLATFORM}-${VSCODE_ARCH}-min-ci"
# REH builds:
npm run gulp minify-vscode-reh
npm run gulp "vscode-reh-${VSCODE_PLATFORM}-${VSCODE_ARCH}-min-ci"
```

---

## Patch System

### How Patches Work

Patches are standard `git format-patch` diffs applied to the cloned VS Code source tree. The `apply_patch()` function in `utils.sh` handles them:

1. Backup the patch file
2. Substitute template variables in the patch
3. Apply via `git apply --ignore-whitespace`
4. Restore the original patch file

### Patch Template Variables

Before a patch is applied, these placeholders are replaced with real values:

| Placeholder | Replaced With |
|---|---|
| `!!APP_NAME!!` | `VSCodium` |
| `!!APP_NAME_LC!!` | `vscodium` |
| `!!BINARY_NAME!!` | `codium` |
| `!!GH_REPO_PATH!!` | `VSCodium/vscodium` |
| `!!ORG_NAME!!` | `VSCodium` |
| `!!ASSETS_REPOSITORY!!` | `VSCodium/vscodium` |
| `!!RELEASE_VERSION!!` | The computed release version string |

### Patch Application Order

1. `patches/*.patch` — all cross-platform patches
2. `patches/insider/*.patch` — only for insider builds
3. `patches/${OS_NAME}/*.patch` — platform-specific patches
4. `patches/user/*.patch` — user custom patches (not tracked)

### Major Patches

| Patch | Purpose |
|---|---|
| `brand.patch` | Renames VS Code → VSCodium throughout (~1300 lines) |
| `cli.patch` | CLI modifications for `codium` binary |
| `telemetry.patch` | Disables telemetry by default |
| `disable-cloud.patch` | Disables cloud sync features |
| `binary-name.patch` | Changes binary name from `code` to `codium` |
| `ext-from-gh.patch` | Points extensions at Open VSX instead of Microsoft |
| `fix-gallery.patch` | Gallery endpoint configuration fixes |
| `policies.patch` | Group Policy definitions |
| `feat-announcements.patch` | Custom announcements system |
| `feat-command-filter.patch` | Command filtering feature |
| `report-issue.patch` | Custom issue reporting endpoint |
| `version-1-update.patch` | Version update logic |
| `optional-tree-sitter.patch` | Tree-sitter optional support |

### Creating/Modifying Patches

```bash
# Work inside the cloned vscode/ directory after patches are applied
cd vscode/
# Make your changes...
git diff > ../patches/my-new-feature.patch
# Or use git format-patch for a commit
```

**Important:** Patch files must use `!!PLACEHOLDER!!` syntax for any value that varies between builds rather than hardcoding strings like `VSCodium` or `codium`.

---

## Code Style and Conventions

### EditorConfig (`.editorconfig`)

- **Indent style:** spaces (2 spaces for all file types)
- **Line endings:** LF (`\n`) on all platforms
- **Charset:** UTF-8
- **Trailing whitespace:** trimmed (except `.patch` files)
- **Final newline:** inserted (except `.patch` and `.svg` files)

### Shell Scripts

- All scripts use `#!/usr/bin/env bash`
- Scripts that modify state use `set -e` (exit on error) or `set -ex` (also print commands)
- Scripts source each other with `. ./script.sh` (POSIX dot sourcing, not `bash script.sh`)
- `shellcheck` directives are used at the top when needed: `# shellcheck disable=SC1091`
- Directory changes include error guards: `cd dir || { echo "error"; exit 1; }`
- Environment variable checks: `[[ -z "${VAR}" ]]`
- Platform detection pattern:
  ```bash
  case "${OS_NAME}" in
    osx)     ... ;;
    windows) ... ;;
    *)       ... ;; # linux default
  esac
  ```
- `sed` compatibility is handled via `gsed()` and `replace()` wrappers in `utils.sh` (supports both GNU sed and BSD sed)

### GitHub Actions Workflows

- YAML indentation: 2 spaces
- Environment variables are passed between jobs via `echo "VAR=value" >> "${GITHUB_ENV}"`
- Retry logic is used for network operations (asset uploads, npm installs)
- `npm install` retries 5 times with backoff (5s, 10s, 20s, 40s, 80s)

---

## Version Scheme

Version strings are computed in `version.sh`:

- `MS_TAG` — upstream VS Code version (e.g., `1.95.3`)
- `MS_COMMIT` — upstream Git commit hash
- `RELEASE_VERSION` — `${MS_TAG}` + time-based patch (day-of-year × 24 + hour)
- `BUILD_SOURCEVERSION` — SHA256 checksum of `MS_COMMIT` for uniqueness

Upstream version tracking is in:
- `upstream/stable.json` — `{ "tag": "...", "commit": "..." }`
- `upstream/insider.json` — same structure

---

## CI/CD Workflows

### Workflow Files (`.github/workflows/`)

| File | Purpose |
|---|---|
| `stable-linux.yml` | Full Linux stable build (compile + package all arches) |
| `stable-macos.yml` | macOS stable build |
| `stable-windows.yml` | Windows stable build |
| `insider-linux.yml` | Linux insider build |
| `insider-macos.yml` | macOS insider build |
| `insider-windows.yml` | Windows insider build |
| `*-spearhead.yml` | Source-distribution-only builds |
| `lock.yml` | Concurrency locking |
| `stale.yml` | Auto-close stale issues/PRs |

### Workflow Triggers

- **`workflow_dispatch`** — manual trigger with inputs: `force_version`, `generate_assets`, `checkout_pr`
- **`repository_dispatch`** — type `"stable"` or `"insider"` for automated triggers
- **`push` to master** — excludes `*.md` and `upstream/*.json` changes
- **`pull_request` to master**

### Build Jobs Flow

```
check → compile → package (per arch, parallel) → release
```

- **check**: determines if new VS Code version exists and build is needed
- **compile**: runs `build.sh` on the appropriate runner
- **package**: runs `prepare_assets.sh` per architecture in parallel
- **release**: uploads assets to GitHub releases via `release.sh`

---

## Platform-Specific Notes

### Linux

- Packages: `.deb`, `.rpm`, `.AppImage`, `.snap`, `.tar.gz`
- Architectures: `x64`, `arm64`, `armhf`, `riscv64`, `loong64`, `ppc64le`
- Build dependencies: `gcc`, `g++`, `make`, `libx11-dev`, `libsecret-1-dev`, `python3`, `git`, `jq`

### macOS

- Packages: `.dmg`, `.zip`
- Architectures: `x64`, `arm64`
- Code signing required for distribution; keys stored in CI secrets
- Custom `~/.gyp/include.gypi` is installed during build, then restored afterward

### Windows

- Packages: `.exe` (Inno Setup), `.msi` (WiX), `.zip`
- Architectures: `x64`, `arm64`
- RTF license file generated at `build/windows/rtf/` before packaging
- Run scripts via Git Bash: `"C:\Program Files\Git\bin\bash.exe" ./dev/build.sh`

---

## Key Files to Understand

| File | Why It Matters |
|---|---|
| `utils.sh` | Common functions used by all scripts — read this first |
| `dev/build.sh` | Entry point for local builds — shows all env var defaults |
| `prepare_vscode.sh` | Shows exactly how patches are applied and in what order |
| `product.json` | Extension allowlists, API proposals, and app identity metadata |
| `upstream/stable.json` | Controls which VS Code version is being built |
| `patches/brand.patch` | Largest patch; illustrates the branding change scope |

---

## Common Tasks

### Check which upstream VS Code version is targeted

```bash
cat upstream/stable.json
```

### Add a new cross-platform patch

1. Clone VS Code and apply existing patches: `./dev/build.sh -o`
2. Make changes inside `vscode/`
3. Generate patch: `cd vscode && git diff > ../patches/my-patch.patch`
4. Use `!!PLACEHOLDER!!` variables as needed (see Patch Template Variables above)
5. Test: `./dev/build.sh -s -o`

### Test a patch without full rebuild

```bash
./dev/build.sh -s -o   # -s = reuse source, -o = skip compilation
```

### Update the tracked upstream VS Code version

```bash
./update_upstream.sh
# Or manually edit upstream/stable.json or upstream/insider.json
```

### Run a local insider build

```bash
./dev/build.sh -i
```

---

## What NOT to Change

- Do **not** hardcode `VSCodium`, `codium`, or `vscodium` strings in patches; use `!!PLACEHOLDER!!` variables so the build system can substitute them
- Do **not** modify files inside `vscode/` directly; they are regenerated on every build — changes belong in `patches/` or `src/`
- Do **not** commit build artifacts or the `vscode/` clone directory
- Do **not** modify `upstream/*.json` manually in most cases — use `update_upstream.sh`
