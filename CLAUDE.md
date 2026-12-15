# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## This Is a Fork

This repo is a personal fork of [`rtl-airband/RTLSDR-Airband`](https://github.com/rtl-airband/RTLSDR-Airband).
Upstream is actively maintained; this fork tracks `main` and carries a small, deliberate delta.

Remotes to expect:

| Remote | Repo | Role |
|---|---|---|
| `origin` | `jschmall/RTLSDR-Airband` (canonical, self-hosted) | This fork; push here |
| `github` | `github.com/jschmall/RTLSDR-Airband` | Read-only push mirror of `origin` (local push URL disabled) |
| `upstream` | `rtl-airband/RTLSDR-Airband` | Source of truth; rebase target |
| `yegors` | `yegors/RTLSDR-Airband` | Reference only — source of the cherry-picked file-output features |

**GitHub is a push mirror, not the working repo.** `origin` is the canonical repo; the GitHub copy is force-pushed from it on every push. Never push, merge a PR, or tag on GitHub: anything done there is overwritten at the next sync. To take a GitHub PR, fetch its branch, merge it into `origin`, and let the mirror carry it back.

**The value of this fork is that it stays close to upstream and remains easy to rebase.**
Keep the local delta small and well understood.

### Fork delta: see [`FORK-DELTA.md`](FORK-DELTA.md)

The full record of every local change (61 numbered items: what changed, why, files, tests, gotchas) lives in
`FORK-DELTA.md`. It is long, so do not read it whole. Before you change an area below, read that section of the
file (search it for the item number or a file name you are touching). Items keep their numbers; references like
"item 42" in code comments, README.md and CHANGELOG.md (including older "CLAUDE.md item N") point there.

| Area | Items |
|---|---|
| [File & call-upload outputs (post_write_script, native rdio-scanner uploads)](FORK-DELTA.md#file--call-upload-outputs-post_write_script-native-rdio-scanner-uploads) | 1, 4, 5, 12, 13, 18, 25 |
| [UDP stream output](FORK-DELTA.md#udp-stream-output) | 2, 3, 6, 9, 11 |
| [Icecast](FORK-DELTA.md#icecast) | 10, 26, 49, 59, 60, 61 |
| [Observability / metrics](FORK-DELTA.md#observability--metrics) | 8, 19, 22, 23, 24 |
| [Correctness / reliability fixes](FORK-DELTA.md#correctness--reliability-fixes) | 14, 15, 16, 17, 20, 21 |
| [SIGHUP config reload](FORK-DELTA.md#sighup-config-reload) | 7 |
| [Dynamic reload / live reconfiguration (`dynamic_reload`, control socket)](FORK-DELTA.md#dynamic-reload--live-reconfiguration-dynamic_reload-control-socket) | 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41 |
| [Cross-instance remote mixer input](FORK-DELTA.md#cross-instance-remote-mixer-input) | 42, 43, 44, 45, 46, 47, 48, 50 |
| [Output thread isolation](FORK-DELTA.md#output-thread-isolation) | 51 |
| [Demodulation](FORK-DELTA.md#demodulation) | 52 |
| [FFT bin selection](FORK-DELTA.md#fft-bin-selection) | 53, 54, 55, 56, 57, 58 |

A new fork change gets the next free number (62) under the matching heading in `FORK-DELTA.md`.
The 2026 UDP "pacing" investigation is under "Resolved issues" in the same file.

### Do not import from `yegors`

The `yegors` fork also contains SRT output support and its own UDP path. The UDP path there is
non-functional — its `O_UDP_STREAM` branch in `process_outputs()` checks squelch and then never
calls `udp_stream_write()`. Neither the SRT work nor that UDP code should be pulled in.

### Upstreaming

Bug fixes that are not personal preference — the `sendto` fix in particular — are candidates for
PRs to `rtl-airband/RTLSDR-Airband`. Open an issue describing the bug before sending a PR.
The `post_write_script` / `min_rx_seconds` features originated with `yegors`; credit accordingly
if they are ever proposed upstream.

## Working Norms

- **Never commit directly to `main`.** Check `git branch --show-current` before committing; if it is `main`, create a branch first. All changes reach `main` through a pull request. Name branches `<prefix>/<short_description>`, where the prefix is the contributor's GitHub username or a category such as `dev` or `fix` (e.g. `dev/drop_macos14_ci`).
- **Keep this file and `FORK-DELTA.md` updated** as changes are made to the codebase. Fork changes get a numbered item in `FORK-DELTA.md`, not prose here.
- **Never guess or make assumptions** — ask clarifying questions when requirements are unclear.
- **All code changes should include unit tests.** When possible, write tests first and implement code to make them pass (TDD).
- **After writing code, review comments** and remove any that don't explain non-obvious behavior — don't comment what the code already says.
- **This fork feeds live public-safety audio.** Changes here affect production Broadcastify feeds.
  Test on a low-priority SDR instance before rolling out.

## Development Environment

The repo is set up for development in VS Code using a devcontainer (`.devcontainer/`). When working
inside the devcontainer, all compile, test, and run commands must be executed inside the container.

Note: the devcontainer has failed to build under GitHub Codespaces (`docker buildx build` exits 1
during container creation). Local builds on Ubuntu without the devcontainer work fine — install the
dependencies directly and build with CMake as below.

Large system test cases for manual runs can be kept outside the repo in `../RTLSDR-Airband_test_cases/` (a sibling of the checkout, so several checkouts can share one copy). The devcontainer mounts it read-only at `system_tests/test_cases/` (gitignored); the pytest suite does not read it. `initializeCommand` creates an empty folder on the host if it is missing, so the container starts without it. This needs a POSIX host shell (macOS, Linux, WSL) and a container rebuild to take effect.

## Wiki Documentation

User-facing documentation lives in this fork's wiki, a separate git repo:
`git@git.schmall.me:jschmall/RTLSDR-Airband.wiki.git` (Forgejo). The GitHub wiki
(github.com/jschmall/RTLSDR-Airband/wiki) is a copy carried by the push mirror; never edit or
push it directly. Upstream's wiki (github.com/rtl-airband/RTLSDR-Airband/wiki) is a different
repo that this one merges from.

- **Edit the fork wiki as part of fork changes.** A change that adds or changes a config key, a
  control socket command, a stats metric, a `Features:` name or a CMake option isn't finished until
  the relevant wiki page documents it (key name, type, default, range, first fork version). The
  README's "Fork-Specific Features" section is the summary; the wiki pages carry the detail.
- **Where things go:** device keys on `Configuring-<driver>-devices`, channel keys on
  `Configuring-channels-for-*`, output keys on `Configuring-<type>-outputs`, globals on
  `Configuring-Global-settings`, metrics on `Channel-usage-statistics`, control socket commands on
  `Live-reconfiguration-via-control-socket`, build options on `Installation`. Larger features get
  their own page (as `Automatic-PPM-correction`, `Device-health-status`,
  `Cross-instance-mixer-input` do), listed in `_Sidebar.md` with "(fork)" and on `Home`'s
  "This fork" list.
- **Style:** match the existing pages (a Syntax block with optional keys commented out at their
  defaults, then "Explanation of keywords"); mark fork-only keys **fork-only**.
- **Links:** keep each `[[...]]` link on one line (one that wraps renders as raw text), and give a
  link to a section a label (`[[Text|Page#anchor]]`).
- **Upstream wiki changes:** merge upstream's wiki master into the fork wiki when bumping to a new
  upstream release, keeping fork sections on conflict.
- Edits to *upstream's* wiki are still only suggested, never made directly.

## Code Review Guidelines

When reviewing code:
- Reference specific files and line numbers (`src/foo.cpp:42`)
- Start with architecture-level concerns before line-level feedback
- Consider SDR/DSP domain context (signal processing constraints, real-time threading, buffer management)
- Verify the testing approach covers the behavior being changed
- Structure feedback clearly: separate blocking issues from suggestions
- Be pragmatic — prefer working correct code over theoretical perfection
- Check for consistency with surrounding code style and conventions

## Project Overview

RTLSDR-Airband is a C++ SDR (Software-Defined Radio) application that receives analog radio voice
channels from SDR devices (RTL-SDR, SoapySDR) and produces MP3 audio streams for Icecast,
file recording, UDP, and PulseAudio.

## Build Commands

Dependencies: libconfig++, libmp3lame, libshout, libfftw3f, librtlsdr, libsoapysdr, libpulse, libcurl (fork-only, for `RDIO_SCANNER`), plus optional libgoogle-perftools for `-DPROFILING=TRUE` (`install_dependencies` installs it only where apt can resolve it; `scripts/build_all_combos` skips the profiling build when `libprofiler` isn't found). Install via `.github/install_dependencies`.

```bash
# Standard debug build with unit tests
cmake -B builds/Debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_UNITTESTS=TRUE
cmake --build builds/Debug -j4

# Release build with NFM and SoapySDR
cmake -B builds/Release -DCMAKE_BUILD_TYPE=Release -DNFM=TRUE -DSOAPYSDR=ON
cmake --build builds/Release -j4

# Run unit tests
./builds/Debug/src/unittests
./builds/Release/src/unittests

# Run the binary
./builds/Debug/src/rtl_airband -c /path/to/config.conf
./builds/Release/src/rtl_airband -c /path/to/config.conf
```

Key CMake flags (all in `src/CMakeLists.txt`):

| Flag | Default | Purpose |
|------|---------|---------|
| `NFM` | OFF | Enable Narrow FM demodulation |
| `PLATFORM` | `native` | Optimization target: `native`, `generic`, `rpiv2` |
| `RTLSDR` | ON | RTL-SDR driver |
| `SOAPYSDR` | ON | SoapySDR (vendor-neutral) driver |
| `PULSEAUDIO` | ON | PulseAudio output |
| `RDIO_SCANNER` | ON | Native rdio-scanner call-upload output (fork-only, needs libcurl) |
| `BUILD_UNITTESTS` | OFF | Build Google Test unit tests |
| `BCM_VC` | OFF | Broadcom VideoCore GPU FFT (RPi v2 only; requires `PLATFORM=rpiv2`, which also turns it on) |

`RTLSDR`, `SOAPYSDR`, `PULSEAUDIO`, and `PROFILING` are hard requirements when ON: if the library is not found, CMake fails at configure time. Pass `-D<FLAG>=OFF` to build without it. The fork-only `RDIO_SCANNER` is the exception: it is still auto-detected, and a build without libcurl silently leaves rdio_scanner out (check the `-v` Features line).

The flag names are `NFM` and `PULSEAUDIO`, **not** `WITH_NFM` / `WITH_PULSEAUDIO`. A `-DWITH_NFM=ON`
typo silently defines an unused cache variable and leaves NFM off. Confirm from the build rather
than from the command line that was typed:

```bash
grep -n "NFM" builds/Release/CMakeCache.txt
```

### `NFM` matters for anything consuming the UDP stream

`WAVE_RATE` is 16000 when NFM is enabled and 8000 when it is not. Any downstream decoder of the raw
UDP PCM must match, or audio plays back at the wrong rate. This fork's deployed builds use `NFM` on.
A config containing `modulation = "nfm"` fails to parse on an AM-only build, which is a useful
implicit confirmation that the flag took effect.

## Code Formatting and Pre-commit

Uses clang-format with Chromium style (indent=4, column limit=200, config in `.clang-format`). The version is pinned only in the `dev` group of `pyproject.toml` (locked in `uv.lock`); the pre-commit hook, the `code_formatting.yml` workflow, and VS Code all run that copy via `uv`, never a distro `clang-format-N`. The dependency is skipped on armv6l (no wheel), so the hook cannot run there. To change the version, edit the pin, run `uv lock`, then `pre-commit run clang-format --all-files`.

```bash
# Install pre-commit hooks (once, after cloning)
pre-commit install

# Run all pre-commit hooks manually
pre-commit run --all-files

# Format C++ source files manually (also used by CI)
pre-commit run clang-format --all-files
```

Hooks are defined in `.pre-commit-config.yaml`. The build/unit-test hook runs when `src/*.cpp`, `src/*.h`, or `CMakeLists.txt` change; the system-test hook also runs when `system_tests/` changes, and only if the build/unit-test step passes.

## CI and Pull Request Checks

Workflows live in `.github/workflows/`. The self-hosted Pi runners, their provisioning, and the Docker image are covered by the `ci-and-docker` skill (`.claude/skills/ci-and-docker/`).

Self-hosted runner security (public repo): `platform_build` is the only self-hosted job and is gated with `if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository` so **fork** PRs never execute on the hardware — keep this guard on any self-hosted job. This complements the repo setting requiring approval for outside collaborators, network-segmented runners, and keeping repo secrets out of these workflows.

**Note**: as of this writing, `gh api repos/.../actions/runs` shows zero workflow runs have ever
executed on this fork's repo despite these workflows being enabled and correctly triggered on
`pull_request`/`push` — none of the ~19 merged PRs so far actually had CI run as a gate. Treat a
local build + `unittests` pass across the relevant configurations as the real pre-merge check
until this is investigated; don't assume a green PR check exists.

**Before submitting a PR**, the pre-commit hooks cover most checks automatically. For build system or config changes not touching `src/`, verify all four cmake configurations build cleanly by hand (Debug and Release, each with and without `-DNFM=TRUE`, all with `-DBUILD_UNITTESTS=TRUE`).

## Version Tagging

`version_bump.yml` runs when a PR is **merged into `main`** and tags the merge commit with [`anothrNick/github-tag-action@1.64.0`](https://github.com/anothrNick/github-tag-action). Configured with `WITH_V: true` (tags look like `v5.3.0`) and `DEFAULT_BUMP: patch`.

The action scans the **full commit message body of every commit between the previous tag and the merge commit** (`git log "$tag_commit".."$commit" --format=%B`) for a bump keyword, so the keyword can live in any commit in the PR — it does not have to be in the merge commit. "Previous tag" means the highest semver tag, not the most recent one by date:

| Keyword in a commit message | Result |
|------|--------|
| `#major` | `v5.3.0` → `v6.0.0` |
| `#minor` | `v5.3.0` → `v5.4.0` |
| `#patch` | `v5.3.0` → `v5.3.1` |
| `#none` | no tag is created |
| none of the above | `DEFAULT_BUMP: patch` applies → `v5.3.1` |

Rules when writing commit messages:

- **Every merged PR creates a tag** unless a commit says `#none`. With `DEFAULT_BUMP: patch`, doing nothing still bumps the patch version, so add a keyword only to ask for something other than a patch.
- **Add `#minor` for a new user-facing feature or a new config option.** Add `#major` for a breaking change — a removed or renamed config key, or changed default behavior.
- **Highest keyword wins**, checked in the order `#major` → `#minor` → `#patch` → `#none`. One `#major` anywhere in the PR's commits bumps major even if other commits say `#minor`.
- **Matching is a plain substring search over the whole message**, body included. Never write these tokens in prose (for example "fixed a #minor issue") — it will bump the version. Refer to them as "the #minor keyword" only outside commit messages.
- **`#minor` and `#major` also publish a GitHub Release** with generated notes; `#patch` and the default bump only create the tag (`if: steps.tag.outputs.part != 'patch'`).
- Squash-merging collapses the PR's commits into one message, so make sure the keyword survives into the squash message.

After tagging, the workflow re-runs `ci_build.yml`, `platform_build.yml`, and `build_docker_containers.yml` against the new tag (a tag pushed with `GITHUB_TOKEN` does not fire their own `tags: ['v*']` triggers, so they have to be dispatched explicitly).

Note that those three dispatch steps are unguarded: on a `#none` merge the action leaves `new_tag` at the **existing** tag, so they re-run against the previous release and republish its container images.

### Version tagging on *this fork*

The section above describes how the tag is produced **upstream**. On this fork `version_bump.yml`
exists but has never actually run (see the CI note above — no workflow run has ever executed on
this repo), so **fork tags are created by hand** on the merge commit and pushed by name:

```bash
git tag -a v7.1.0 -m "..." && git push origin v7.1.0
```

This fork tags its own releases in the same `vN.N.N` namespace upstream uses, so its numbers must
stay **above** upstream's latest to be unambiguous — `v7.1.0` sits above upstream `v7.0.0` (#582), leaving
room for upstream `v7.0.x` patch releases. Also
check whether any upstream commit being merged is still **untagged** and carries a bump keyword:
upstream will tag it later, and the fork must leave room for that. `v6.3.0` skips `v6.2.0` because
upstream #574 (`#minor`, merged here) had no tag yet at merge time.

**This rule was broken more than once, and three names now clash.** Upstream later tagged its own `v6.3.0`
(#580) and `v6.3.1` (#581), which point at different commits from the fork's tags of the same
names. The same is true of `v5.3.0`: the fork's `v5.3.0` (`86d25de`) exists only in the local clone,
not on `origin`, and upstream's `v5.3.0` is a different commit. Neither name tells you which project a build came from, so use the `-v` `Features:` line
(item 44) to identify a fork build. Because of the clash, `remote.upstream.tagOpt` is set to
`--no-tags` in the local clone, and upstream tags are fetched under a separate namespace instead:

```bash
git config remote.upstream.tagOpt --no-tags
git config --add remote.upstream.fetch '+refs/tags/*:refs/tags-upstream/*'
git log -1 refs/tags-upstream/v7.0.0   # inspect an upstream tag without clashing with a fork tag
```

Older upstream tags fetched before that change (through `v7.0.0`, minus the three clashing names)
still sit in the local `refs/tags/` namespace. They are deliberately **not pushed to `origin`**, which is why `git push --tags` must
never be used here — the README's fork-version badge reads `origin`'s tags and would otherwise
start reporting upstream's release as this fork's. `scripts/find_version` (and therefore
`rtl_airband -v`) reports `git describe` against whichever tag is nearest in local history, so it
can name an upstream tag on an untagged working tree; that's expected, not drift.

`origin` mirrors to GitHub, and the mirror copies **every** tag on `origin`, so an upstream tag pushed to
`origin` by mistake lands on GitHub (and in the badge) within seconds. If that happens, delete it from
`origin` (`git push origin --delete refs/tags/<tag>`) and force a mirror sync. Tag and branch
*deletions* don't trigger a sync on their own; they otherwise reach GitHub only at the next scheduled
sync (up to 8h). The fork's own tags on `origin` are exactly: `v5.5.0`, `v6.3.0`, `v6.3.1`, `v6.4.0`,
`v6.5.0`, `v6.6.0`, `v6.7.0`, `v7.1.0`, plus any created since.

`CHANGELOG.md` is fork-only (upstream has none) and is **not** currently kept in sync — it stops
at 2026-07-23 and predates fork-delta items 27-42 entirely. Treat this file's numbered fork-delta
list, not `CHANGELOG.md`, as the authoritative record of what the fork carries.

## System Tests

End-to-end tests live in `system_tests/`. They run the actual binary against generated IQ files and validate the audio output (MP3 duration, rawfile size). Managed with [uv](https://docs.astral.sh/uv/).

```bash
# Run system tests (requires Release binaries — run scripts/run_unit_tests first)
scripts/run_system_tests
```

Python tooling (formatter, import sorter, linter) is configured in the repo-root `pyproject.toml` under `[tool.black]`, `[tool.isort]`, and `[tool.pylint]`. Run them manually from the repo root:

```bash
uv run black system_tests/
uv run isort system_tests/
uv run pylint system_tests/conftest.py system_tests/helpers/ system_tests/tests/
```

## Architecture

### Reception Pipeline

```
SDR device (input-*.cpp)
  → RX thread → circular sample buffer
  → demod thread: FFT (FFTW3) → demod (AM/NFM) → filter → CTCSS → squelch → AGC
  → channel output handlers
  → output thread: MP3 encode (lame) → Icecast / file / UDP / PulseAudio
```

Device modes, the threading model, and the config format are documented in `src/CLAUDE.md` (loaded when working under `src/`).

### Unit Tests

Tests use Google Test (fetched via CMake FetchContent). In this fork the `unittests` binary links
`config.cpp` but not `rtl_airband.cpp`. Every global that `config.cpp` reads therefore needs a
test-side definition, with the same default, in `src/test_live_reconfig.cpp`. Upstream's tests
don't link `config.cpp`, so an upstream merge that adds a global (e.g.
`global_split_tx_drop_shorter_than`, #580) builds fine upstream and fails to link here. Test files in `src/test_*.cpp` cover filters, squelch, CTCSS, helper functions, and signal generation. `src/test_base_class.h` provides test utilities.

## Deployment Context

Deployment-specific notes (build/SDR host, audio consumers, addresses, per-instance setup) live in
`CLAUDE.local.md`, which is gitignored. Keep anything that identifies the production network there,
not here: this repo is public.

General lessons that apply to any deployment:

- `sudo make install` places the binary at `/usr/local/bin/rtl_airband`. Running instances pick up
  a new binary on their next restart; restart them one at a time and confirm each comes back clean.
- `rtl_airband -v` can print a git hash rather than a semantic version on untagged builds; that is expected.
- Per-instance channel configs live outside this repo and are not committed.
- Once an instance's config sets `control_socket_path` (`dynamic_reload`, item 27), its systemd
  unit must set `User=`/`Group=` to a non-root service account (the control socket's `SO_PEERCRED`
  check rejects clients whose UID differs from the daemon's).
- **That non-root account also needs USB device access**: add it to `plugdev`
  (`sudo usermod -aG plugdev <service-account>`), the group librtlsdr's udev rule grants access to.
  Without it the failure is a misleading `RTLSDR device with serial number N not found`, because
  `rtlsdr_find_device_by_serial()` (`src/input-rtlsdr.cpp`) discards the return code of
  `rtlsdr_get_device_usb_strings()`, a known robustness gap not yet fixed. Also documented in
  `init.d/rtl_airband.service`.
