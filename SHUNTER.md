# `fd` CI converted to Shunter

This repository is a showcase fork of [`sharkdp/fd`](https://github.com/sharkdp/fd) demonstrating how a cross-platform Rust CLI's formatting, Clippy linting, Cargo build/test, binary smoke testing, shell-completion generation, and SHA-256 checksummed release packaging run identically **locally** (with breakpoints and variable inspection in [Shunter](https://getshunter.github.io/)) and **in GitHub Actions** using [`getshunter/shunter-action@v1`](https://github.com/getshunter/shunter-action).

## Before vs. After

- **Before:** [`CICD.yml`](.github/workflows-upstream/CICD.yml) mixed `cargo metadata` + `jq`, GNU `make completions`, and `bash scripts/create-archive.sh` across separate jobs (moved to `.github/workflows-upstream/` so only Shunter CI runs in this fork).
- **After:**
  - One cross-platform Flowbook: [`fd.flowbook`](fd.flowbook)
    - **`main`** (CI entry point): `metadata` (native TOML `read-data-value` on `Cargo.toml`) → `checks` (`parallel` `cargo fmt` + `cargo clippy`) → `build` → `test` → `smoke-test` (version check + sample search) → `package` (native completion generation, `.zip`/`.tar.gz` `create-archive`, `write-checksums`, and `verify-checksums`).
    - **`local-build`** & **`check-dev-env`** (*Local Development*): Locate Cargo/Rustc/Rustup (including `~/.cargo/bin`) and run `main` locally.
  - One thin GitHub Actions wrapper: [`.github/workflows/shunter-ci.yml`](.github/workflows/shunter-ci.yml) running across `ubuntu-24.04` and `windows-2022`.

## Debug this CI build locally in Shunter

1. Install [Shunter](https://getshunter.github.io/download/) (Windows x64 or Linux x64).
2. Clone this repository and open `fd.flowbook` in Shunter.
3. Run **Local Development → Check local dev environment** (`check-dev-env`) to verify Cargo, Rustc, and Rustup, then run **Local Development → Local check, build, test, and package** (`local-build`) or press **`F10`** on `main`.

Or run headlessly with `shunt`:

```sh
shunt run fd.flowbook --flow local-build --html-log .shunter/report.html
```
