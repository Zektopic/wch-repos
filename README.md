# WCH Repos (`Zektopic/wch-repos`)

[![CI](https://github.com/Zektopic/wch-repos/actions/workflows/ci.yml/badge.svg)](https://github.com/Zektopic/wch-repos/actions/workflows/ci.yml)

An umbrella Git repository aggregating **52** WCH (WinChipHead / `openwch` & `WCHSoftGroup`) microcontroller SDKs, drivers, toolchains, and related repositories as Git submodules, paired with hardened Bash utilities for bulk-cloning and updating public repositories from GitHub, Bitbucket, and GitLab.

## Table of Contents

- [Repository Contents](#repository-contents)
- [Quick Start (Submodules)](#quick-start-submodules)
- [Bulk Repo Cloner Scripts](#bulk-repo-cloner-scripts)
  - [Prerequisites](#prerequisites)
  - [`clone-by-url`](#clone-by-url)
  - [`github-clone-public-repos`](#github-clone-public-repos)
  - [`bitbucket-clone-public-repos`](#bitbucket-clone-public-repos)
  - [`gitlab-clone-public-repos`](#gitlab-clone-public-repos)
  - [Optional Environment Variables](#optional-environment-variables)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Repository Contents

All 52 submodules are declared in [`.gitmodules`](.gitmodules):

| Upstream / Group | Count | Highlights |
| --- | ---: | --- |
| [`openwch`](https://github.com/openwch) | 25 | MCU SDKs (`ch32v003`, `ch32v002_004_005_006_007`, `ch32v103`, `ch32v20x`, `ch32v307`, `ch32f20x`, `ch32x035`, `ch55x`, `ch569`, `ch583`, `ch592`, `ch641`, `ch643`, `ch9141`, `ch334`, `ch34x`), `arduino_core_ch32`, `board_manager_files`, `openocd_wch`, `risc-none-embed-gcc`, `usb-jtag-spi`, `schpcb_lib`, `nfc`, `RISC-V_ESC`, `ch32_training_documentation` |
| [`WCHSoftGroup`](https://github.com/WCHSoftGroup) | 22 | Linux/macOS/Windows drivers & tools (`WCHSoftGroup_ch341ser_linux`, `WCHSoftGroup_ch343ser_linux`, `WCHSoftGroup_ch347`, `WCHSoftGroup_ch34xser_macos`, `WCHSoftGroup_wchisp_linux`, `WCHSoftGroup_tty_uart`, `WCHSoftGroup_ch390_linux`, `WCHSoftGroup_ch397_linux`, `WCHSoftGroup_ch9344ser_linux`, `WCHSoftGroup_SerialPortDemo-Win`, `WCHSoftGroup_books`, etc.) |
| Other | 5 | `PengKun-PK_SerialPortCommunication`, `E_Card`, `mobinsheng_books`, `github_CopilotForXcode`, `github_copilot.vim` |

Root helper scripts:

```text
.
├── clone-by-url                    # Dispatch to GitHub, Bitbucket, or GitLab cloner by URL host
├── github-clone-public-repos       # Bulk clone/update public repos for a GitHub user
├── bitbucket-clone-public-repos    # Bulk clone/update public repos for a Bitbucket workspace/user
├── gitlab-clone-public-repos       # Bulk clone/update public repos for a GitLab user/instance
├── .gitmodules                     # 52 pinned submodule definitions
└── .github/
    ├── dependabot.yml              # Automated GitHub Actions dependency updates
    └── workflows/ci.yml            # Bash syntax, ShellCheck, and .gitmodules CI checks
```

## Quick Start (Submodules)

Clone the repository and initialize only the submodules you need (recommended, since all 52 submodules combined are large):

```bash
git clone https://github.com/Zektopic/wch-repos.git
cd wch-repos

# Example: initialize specific WCH SDKs or drivers
git submodule update --init --depth 1 ch32v003 openocd_wch WCHSoftGroup_wchisp_linux
```

To initialize all submodules at once:

```bash
git submodule update --init --recursive
```

> **Note:** The `E_Card` submodule in `.gitmodules` uses an SSH URL (`git@github.com:manupawickramasinghe/E_Card.git`), which requires an authenticated GitHub SSH key. If you do not have SSH access configured, initialize individual submodules by name as shown above.

## Bulk Repo Cloner Scripts

A set of Bash scripts to clone or update all public repositories for a profile on GitHub, Bitbucket, or GitLab. If a repository already exists in the target directory, the scripts run `git -C <repo_dir> pull` to update it.

### Prerequisites

- `bash` (4.0+)
- `curl`
- `git`
- `jq`

### `clone-by-url`

Automatically detects the hosting service (`github.com`, `bitbucket.org`, or a GitLab instance) from the provided URL and delegates to the corresponding script.

```bash
./clone-by-url <repo_url> [target_directory]
```

- `<repo_url>`: Repository or profile URL from GitHub, Bitbucket, or GitLab.
- `[target_directory]` (optional): Directory where repositories will be cloned (defaults to the current working directory).

Examples:

```bash
./clone-by-url https://github.com/openwch
./clone-by-url https://github.com/openwch/ch32v003 ./wch-sdks
```

### `github-clone-public-repos`

Fetches all paginated public repositories for a GitHub user via the GitHub REST API and clones or updates them.

```bash
./github-clone-public-repos <username_or_url> [target_directory]
```

Examples:

```bash
./github-clone-public-repos openwch
./github-clone-public-repos https://github.com/openwch/ch32v003 ./repos
```

### `bitbucket-clone-public-repos`

Fetches all paginated public repositories for a Bitbucket workspace/user via the Bitbucket 2.0 API (HTTPS clone URLs) and clones or updates them.

```bash
./bitbucket-clone-public-repos <username_or_url> [target_directory]
```

Example:

```bash
./bitbucket-clone-public-repos <workspace> ./repos
```

### `gitlab-clone-public-repos`

Fetches all paginated public projects for a GitLab user on `gitlab.com` or a self-hosted GitLab instance via the GitLab v4 API and clones or updates them.

```bash
./gitlab-clone-public-repos <gitlab_url_or_username> [target_directory]
```

- `<gitlab_url_or_username>`: A bare username (defaults to `gitlab.com`), `<host>/<username>`, or full URL `https://<host>/<username>[/...]`.
- `[target_directory]` (optional): Directory where repositories will be cloned (defaults to the current working directory).

Examples:

```bash
./gitlab-clone-public-repos gitlab.com/<username>
./gitlab-clone-public-repos https://gitlab.example.com/<username> ./repos
```

### Optional Environment Variables

To avoid unauthenticated API rate limits, you may export tokens in your shell environment (never commit tokens to the repository):

| Variable | Used By | Purpose |
| --- | --- | --- |
| `GITHUB_TOKEN` | `github-clone-public-repos` | Sent as `Authorization: Bearer <token>` to `api.github.com` |
| `GITLAB_TOKEN` | `gitlab-clone-public-repos` | Sent as `PRIVATE-TOKEN: <token>` to the GitLab API |

## Security

See [`SECURITY.md`](SECURITY.md) for supported versions and private vulnerability reporting. Do not open public issues for security vulnerabilities.

## Contributing

Issues and pull requests are welcome. Keep changes focused, validate shell scripts with `bash -n` and `shellcheck`, and avoid committing generated/build artifacts or secrets.

## License

No license has been specified yet for this repository. Individual submodules retain their own upstream licenses. Until the owner adds a `LICENSE` file, all rights are reserved — please open an issue before reusing repository scripts.
