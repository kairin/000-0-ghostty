```mermaid
flowchart TB
    subgraph Rules["Rules and navigation"]
        W["000-0-workspace<br/>Shared policies, procedures and architecture"]
        M["000-0-manifest-core<br/>Public setup guide and bootstrap script"]
        S["000-0-ASD-STE100<br/>Writing standards and prose checker"]
    end

    subgraph Operations["Machine setup and automation"]
        A["000-0-ai<br/>AI configuration, skills, safeguards<br/>and update command"]
        D["000-0-dotfiles<br/>Machine and Bash setup<br/>Development-tool catalog, doctor and installer"]
        P["000-0-password<br/>Encrypted secrets and with-secret"]
    end

    subgraph Specialist["Terminal and database guidance"]
        G["000-0-ghostty<br/>Terminal configuration and integration"]
        TM["000-0-tmux-cheat-sheet<br/>Persistent terminal and agent sessions"]
        T["000-0-tables<br/>Database stack, research and reusable patterns"]
    end

    W -. "shared policies" .-> Operations
    W -. "shared policies" .-> Specialist
    M -. "links to responsibility map" .-> W
    S -. "writing standards" .-> W
    S -. "source for ste-writing skill" .-> A

    A -->|"calls development-tool checks and repairs"| D
    A -->|"builds Ghostty, installs Kitty, and checks configuration"| G

    D -. "Bash integration and fonts" .-> G
    D -. "provides tmux" .-> TM
    TM -. "guidance for running agent sessions" .-> A

    P -. "secrets when required" .-> A
    P -. "credentials when required" .-> T
```

## Core repository connections

Solid arrows show operational connections. Dotted arrows show guidance, navigation, or support.


Workspace policies and STE writing rules apply to all ten core repositories. The manifest lists all ten.

# 000-0-ghostty

```mermaid
flowchart TD
    A["000-0-ai update command"] --> B["Verify signed Ghostty release and build Flatpak"]
    B --> C["Ghostty terminal"]
    D["config.ghostty and host Bash integration"] --> C
    C --> K["Kitty, installed after Ghostty"]
    E["000-0-dotfiles fonts and Bash setup"] --> C
```

<!-- key-information:start -->
## Key information

- **Description:** Runs the Ghostty terminal on RHEL 10 and Fedora Asahi Remix (aarch64) as a Flatpak built from the signed release, with bash integration and the current configuration.
- **Tier:** `0`. Core. Every project must follow its rules, with no exceptions.
- **Needs:** The `update` command from 000-0-ai, Flatpak, and the Nerd Fonts and bash setup from 000-0-dotfiles.
- **Gives:** The Ghostty terminal with current GTK and libadwaita, and its configuration.
- **Scope:** Ghostty is the preferred terminal. The `update` command also installs Kitty after it. Updater 1.0.034 and later supports RHEL 9. It skips a missing Ghostty only if the measured OpenGL core profile is below 4.0.
- **On a new computer:** set it up step 7 of 7 in the core tier.

This folder is part of the `~/Apps` SOP (Standard Operating Procedure). The
number in its name is its tier. View the current
[core repository map](https://github.com/kairin/000-0-workspace/blob/main/docs/workspace-layout.md#how-the-core-repositories-work-together).
The map is in the private workspace repository; GitHub access is required.

| Folder | Tier | Goal | GitHub |
|---|---|---|---|
| `000-0-dotfiles` | 0 | Every computer works the same way | [000-0-dotfiles](https://github.com/kairin/000-0-dotfiles) |
| `000-0-ASD-STE100` | 0 | Every document is clear to a reader who is not a developer | [000-0-ASD-STE100](https://github.com/kairin/000-0-ASD-STE100) |
| `000-0-password` | 0 | No key gets to a program that does not need it | [000-0-password](https://github.com/kairin/000-0-password) |
| `000-0-ai` | 0 | AI tools work the same way on every computer and follow the SOP | [000-0-ai](https://github.com/kairin/000-0-ai) |
| `000-0-workspace` | 0 | All repositories in `~/Apps` stay healthy and consistent | [000-0-workspace](https://github.com/kairin/000-0-workspace) |
| `000-0-tables` | 0 | You never research the same database question twice, and what you know links across repositories | [000-0-tables](https://github.com/kairin/000-0-tables) |
| **000-0-ghostty** | 0 | The terminal is current, verified and the same on every computer | [000-0-ghostty](https://github.com/kairin/000-0-ghostty) |
| `000-0-tmux-cheat-sheet` | 0 | Persistent terminal and agent sessions | [000-0-tmux-cheat-sheet](https://github.com/kairin/000-0-tmux-cheat-sheet) |
| `000-0-manifest-core` | 0 | Public setup guide and bootstrap script | [000-0-manifest-core](https://github.com/kairin/000-0-manifest-core) |
| `000-111-learn` | 111 | Write very small, fast programs that run close to the hardware | [000-111-learn](https://github.com/kairin/000-111-learn) |
<!-- key-information:end -->

This repository holds the Ghostty configuration and the facts about how
Ghostty is installed. It has no install script. The command that installs and
updates Ghostty is in 000-0-ai.

## Contents

| Path | What it is | Install location |
|---|---|---|
| `config.ghostty` | The Ghostty configuration: font, Catppuccin Mocha theme, window, clipboard and keybinds. | `~/.var/app/com.mitchellh.ghostty/config/ghostty/config.ghostty` |
| `bashrc.d/90-ghostty.sh` | Loads Ghostty's bash integration in the host shell. It loads after the other `~/.bashrc.d` tools and before ble.sh attaches (`99-blesh-attach.sh`). | `~/.bashrc.d/90-ghostty.sh` |

## Where each part lives

| Part | Repository | Path |
|---|---|---|
| Install and update command (`update`) | [000-0-ai](https://github.com/kairin/000-0-ai) | `local-bin/update`, installed by `local-bin/install-update.py`. Documentation: README section "Update command" and its "Ghostty" subsection. |
| Agent skill and Claude prompt hook for updates | [000-0-ai](https://github.com/kairin/000-0-ai) | `skills/update/SKILL.md`, `hooks/claude/update_reminder.py` |
| Nerd Fonts | [000-0-dotfiles](https://github.com/kairin/000-0-dotfiles) | `docs/nerd-fonts.md` |
| Bash setup and `~/.bashrc.d` (ble.sh, Starship, atuin, fzf, zoxide, direnv) | [000-0-dotfiles](https://github.com/kairin/000-0-dotfiles) | `docs/configuration-reference.md` (section bash), `docs/rhel-10-setup.md` |
| Routine maintenance (run `update`) | [000-0-workspace](https://github.com/kairin/000-0-workspace) | README section "AI, Bash tool and Ghostty maintenance" |
| Ghostty configuration | This repository | `config.ghostty`, `bashrc.d/90-ghostty.sh` |

## Why a Flatpak

Ghostty is not in the RHEL 10 or EPEL 10 repositories. A native build works,
but RHEL 10 has older GTK and libadwaita than Ghostty can use:

| Library | RHEL 10 | GNOME 49 Flatpak runtime | Ghostty 1.3-era build |
|---|---|---|---|
| GTK | 4.16 | 4.20 | 4.20 |
| libadwaita | 1.6 | 1.8 | 1.8 |

This table describes the environment considered for the Ghostty 1.3-era build;
it is not a current compatibility matrix. Each release's own Flatpak manifest
selects its runtime, SDK and compiler. Check the exact release source before a
build. RHEL 10 has older system GTK libraries, so the Flatpak build avoids a
native build against those system libraries.

The release source declares a minimum Zig version, and the Flatpak dependency
manifest selects the bundled Zig version. For Ghostty 1.4.0, [`build.zig.zon`](https://github.com/ghostty-org/ghostty/blob/v1.4.0/build.zig.zon)
requires Zig 0.17.0, while [`flatpak/dependencies.yml`](https://github.com/ghostty-org/ghostty/blob/v1.4.0/flatpak/dependencies.yml)
downloads Zig 0.16.0 for x86_64 and aarch64. This is a release-source and
Flatpak dependency mismatch; it is not an EPEL package issue. Updater 1.0.027
and later build with the exact Zig release that the signed `build.zig.zon`
requires. That Zig release is downloaded from ziglang.org, checked with
minisign, and used on a copy of the build inputs. Updater 1.0.028 fetches
pinned Git source commits by hash. Ghostty 1.4.0 was installed on RHEL on
2026-11-09 through `update`. The earlier state is described in the
[universal update handover](../000-0-ai/docs/operations/universal-update-handover-2026-10-31.md).

On Fedora Asahi Remix (aarch64), the installed Flatpak ref is
`app/com.mitchellh.ghostty/aarch64/tip`. Its origin is `ghostty1-origin`.
On 2026-11-13, a legacy install had no provenance receipt, so the check showed
UNVERIFIED. `update --only ghostty --rebuild-ghostty` rebuilt Ghostty and
fixed this.

## Install on a new computer

Do the steps for 000-0-dotfiles (Nerd Fonts, bash) and 000-0-ai (`update`)
first.

Updater 1.0.027 or later installs Ghostty and its mapped build prerequisites through
supported routes. A graphical helper is needed only when a required privileged
package operation needs authorization. If the required tools are already
installed, the user-scope Flatpak build needs no helper. If the user Flathub
remote is absent, the updater adds the canonical remote with
`flatpak remote-add --user --if-not-exists`. It preserves an existing Flathub
remote and does not add APT or DNF sources.

The commands below describe first setup on RHEL 10. They use RHEL and EPEL
repositories. Fedora Asahi uses Fedora repositories and does not use EPEL.
Ubuntu setup is outside these instructions.

1. Install the build tools and add the Flathub remote:

   ```bash
   sudo dnf install flatpak-builder minisign
   flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   ```

   `flatpak` is in RHEL 10. `flatpak-builder` is in AppStream and `minisign`
   is in EPEL.

   Flathub is used only for the GNOME runtime and SDK of this build. This is
   the one exception to the "no Flathub" rule. Other applications stay RPM
   packages. See `docs/decisions.md` in 000-0-dotfiles, entry 2026-10-11.

2. Build and install Ghostty:

   ```bash
   update --only ghostty
   ```

   The command downloads the newest release, checks its minisign signature,
   builds it and installs it as the user Flatpak `com.mitchellh.ghostty`.
   The first build also installs the GNOME runtime and SDK (about 2 GB) and
   takes several minutes. Expect: `ghostty: okay (updated none -> X.Y.Z; ...)`.

3. Install the configuration from this repository:

   ```bash
   mkdir -p ~/.var/app/com.mitchellh.ghostty/config/ghostty ~/.bashrc.d
   cp config.ghostty ~/.var/app/com.mitchellh.ghostty/config/ghostty/config.ghostty
   cp bashrc.d/90-ghostty.sh ~/.bashrc.d/90-ghostty.sh
   ```

4. Check the configuration:

   ```bash
   flatpak run com.mitchellh.ghostty +validate-config
   ```

   Expect: no output and exit code 0.

5. Start Ghostty from the application menu, or run
   `flatpak run com.mitchellh.ghostty`.

## Update

> The updater release is **1.0.048**, owned by `000-0-ai` and tagged
> [`update-v1.0.048`](https://github.com/kairin/000-0-ai/releases/tag/update-v1.0.048).

Mailbox enrollment is optional and does not change the Ghostty build policy.
See its [installed-file inventory](../000-0-ai/README.md#installed-files) for
all destinations. Both installation modes copy the command and fingerprint
metadata; full installation also refreshes shared instructions, catalogued
skills, the Claude reminder hook, and existing Antigravity status line files. `--command-only` leaves agent integration
untouched. Neither installer mode installs or updates applications.

The command starts with its own version and code release date.
`update --version` displays just this identity without updating applications
or contacting the network; it does not report application versions.

Run `update` (all tools) or `update --only ghostty`. The command compares the
installed Flatpak with the highest numeric `X.Y.Z` or `vX.Y.Z` tag among
the first 100 tags returned by `ghostty-org/ghostty`. This target is discovered
at run time; the updater does not pin a Ghostty release number. If
Ghostty is missing or older, it builds and installs the new release in place,
checks that it starts, and removes the build files and unused Flatpak
runtimes. Restart Ghostty to use the new version. `flatpak update` does not
update Ghostty, because it is a local build.

To force a rebuild, run
`update --only ghostty --rebuild-ghostty`. Use it when the result says
"Ghostty provenance UNVERIFIED (legacy install has no provenance receipt)".
A legacy install is a Ghostty that an older updater built, so it has no
receipt. The rebuild writes the receipt.

The result reports version evidence and identifies numeric tags as the target
source. Expected per-tool failures are reported without preventing other
selected tools from updating. The updater itself is a tested copy from
`000-0-ai`: `update --check-self` compares local source and installation
fingerprints without updating applications. After reviewed updater changes,
refresh the command with
`python3 ~/Apps/000-0-ai/local-bin/install-update.py --command-only`.
The full installer also refreshes AI context,
skills and the reminder hook. See the shared
[update procedure](../000-0-ai/README.md#update-command).

## Facts about the Flatpak

- **Configuration folder.** Inside the Flatpak, `XDG_CONFIG_HOME` is
  `~/.var/app/com.mitchellh.ghostty/config`. Ghostty does not read
  `~/.config/ghostty`. Ghostty 1.3 uses the file name `config.ghostty`.
- **Shell.** Ghostty starts your login shell on the host, not in the sandbox.
- **Bash integration.** Ghostty cannot inject its bash integration from the
  Flatpak, because the sandbox cannot open the Flatpak install folder. It
  logs `shell could not be detected`. `bashrc.d/90-ghostty.sh` sources the
  same file from the host. This turns on the `sudo` and `title` features in
  `config.ghostty`. The SSH features require a Ghostty executable available
  to Bash at `$GHOSTTY_BIN_DIR/ghostty`. When that path is missing, Bash uses
  its normal SSH command. The file name starts with `90-` so that it
  loads before ble.sh attaches. Tested on 2026-10-11 with ble.sh, Starship
  and atuin: all Ghostty hooks are active.
- **TERM.** Ghostty sets `TERM=xterm-ghostty` and points `TERMINFO` to a host
  path in the Flatpak install. Programs on the host find it, so no `terminfo`
  install is needed.
- **Home folder.** The Flatpak can read your home folder but cannot write to
  it. Programs that you run in the terminal run on the host and are not
  limited.

## Change the configuration

1. Edit `config.ghostty` in this repository.
2. Copy it to the install location (step 3 above).
3. Run `flatpak run com.mitchellh.ghostty +validate-config`.
4. Press `Ctrl+Shift+,` in Ghostty to reload the file.

Rules for the file:

- Do not add `background-blur`. It causes crashes on Linux.
- Keep `scrollback-limit` at 50000 or lower.
- Use a font that `fc-list : family | grep 'Nerd Font Mono'` shows.

## Core repository sync in `update`

Read the [shared update procedure](../000-0-workspace/docs/update-and-development-tools.md)
and [repository protection requirements](../000-0-workspace/docs/repository-protection.md).
They are instructions to read before maintenance work.

## Update startup and automatic calls

Run `update` as your normal user for routine maintenance. It calls the doctor
and installer automatically when needed.

```mermaid
flowchart TD
    A["update · 000-0-ai"] --> B["Sync ten core repos and restore local work"]
    B --> C["Check published updater and restart if newer"]
    C --> D["Check required dev tools · 000-0-dotfiles"]
    D --> E["Repair missing or broken tools, then check again"]
    E --> F["Update selected AI tools, Bash tools, Ghostty and Kitty"]
    F --> G["Check Ghostty primary font (ghostty config) and report terminal summary"]
```

Read `../000-0-workspace/docs/update-and-development-tools.md` for commands,
repair rules, ownership, and failure paths. Also read
`../000-0-workspace/docs/repository-protection.md` before maintenance work.

## Workflow review — 2026-10-15

The live run found numeric Ghostty version `1.3.1`, equal to its numeric tag
target. The binary's `1.3.1-dev+0000000` and `tip` labels are expected for an
official release source-tarball build unless its version string is overridden;
they do not by themselves identify a nightly build.

Updater 1.0.027 implements the build receipt. It records the source tag,
archive digest, signature result, build flags and installed Flatpak commit.
The receipt supports source-provenance checks in addition to numeric
freshness. RHEL 1.4.0 provenance was VERIFIED on 2026-11-09. Fedora Asahi
provenance was VERIFIED on 2026-11-13, after the rebuild, and again in the
update run of 2026-11-16. See
the owner's [adversarial workflow review](https://github.com/kairin/000-0-workspace/blob/86d01c4b3db6edffbaa92a426b117fd30d6cee3e/docs/update-workflow-review-2026-10-15.md)
and its upstream Ghostty references.

## Office toolset and Node.js policy (2026-10-15)

The earlier office installation used updater `1.0.002` and development tools `1.0.002`.
The office checks did not rebuild Ghostty or establish its latest release status.
Ghostty updates remain part of the updater in `000-0-ai`.
The shared Node.js LTS policy does not change Ghostty release selection.

See the [office installation record and shared version policy](../000-0-workspace/docs/office-toolset-2026-10-15.md).

## Future considerations

The `update` command and its build/install adapters are owned by `000-0-ai` (with
font config helpers in `000-0-dotfiles`). The following gaps are recorded for
future consideration:

- **Flatpak branch and tag discovery (`GH-01`):** `update` hardcodes the `tip`
  Flatpak branch (`app/com.mitchellh.ghostty/<arch>/tip`) and inspects only the
  first 100 tags returned by GitHub for `ghostty-org/ghostty`. Future updates
  could read the target branch from the verified Flatpak manifest and paginate
  tag discovery if tags exceed 100.
- **Configuration parity scope (`GH-02`):** `ghostty config` checks and updates
  only the primary `font-family` line in `config.ghostty`. Changes to keybinds,
  `shell-integration-features`, `scrollback-limit`, or `bashrc.d/90-ghostty.sh`
  are not checked or synced by `update`.
- **Wayland, Asahi, and Flatpak runtime updates (`GH-03`, `GH-04`):** `update`
  measures OpenGL via `glxinfo -B`, which needs X11/XWayland and returns unknown
  on pure Wayland; on Asahi KDE/Wayland, Ghostty logs `desktop env: other`.
  Also, when the installed Ghostty version matches the target tag, `update` does
  not refresh Flatpak GNOME runtimes or Mesa GL extensions.
- **Zig compiler gate and Kitty on `aarch64` (`GH-05`, `GH-06`):** Ghostty
  builds in `000-0-ai` fail closed (`CompilerRefused`) unless `build.zig.zon`
  declares a plain `X.Y.Z` `.minimum_zig_version`. For Kitty, source-build
  fallback is intentionally limited to `rhel` on `x86_64` per owner policy;
  `aarch64` hosts (including Fedora Asahi Remix with 16k kernel pages) use the
  digest-verified release binary only.
