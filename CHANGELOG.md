# Changelog

## 2026-12-15: Current updater 1.0.047

- README: sync the current updater release to `1.0.047` (`update-v1.0.047`).

## 2026-12-15: Current updater 1.0.046 and future considerations

- README: sync the current updater release to `1.0.046` (`update-v1.0.046`), list
  all 10 core repositories in the Key Information table, and include
  `ghostty config` and `terminal` summary steps in the workflow diagram.
- README: add the Future considerations subsection (`GH-01`..`GH-06`).
- AGENTS.md: include Fedora Asahi Remix (`aarch64`) alongside RHEL 10 in the
  project overview.

## 2026-12-03

- Use host OpenSSH when the Ghostty Flatpak starts Bash without a Ghostty
  executable available to the shell.

## 2026-11-16: Current updater 1.0.039

- README: the updater release is 1.0.039 (#295, #296 and #297 moved it from
  1.0.036 through 1.0.037 and 1.0.038).
- README: name Fedora Asahi Remix (aarch64), add its Flatpak ref and origin,
  add `--rebuild-ghostty`, add Kitty to the update diagram, and record
  Asahi provenance as VERIFIED on 2026-11-13 and 2026-11-16.
- AGENTS.md: the `update` row names Kitty.

## 2026-11-15: Current updater 1.0.036

- README: the updater release is 1.0.036.

## 2026-11-14: Docs drift fixes

- README: the updater release is 1.0.035. Add Kitty and RHEL 9 scope.
- config.ghostty: correct the font comment.
- Website artifact intent: the shared plan exists.

## 2026-11-12: Current updater 1.0.033

- README: the updater release is 1.0.033 (`update-v1.0.033`).

## 2026-11-09: Correct the current updater version

- README: the updater release is 1.0.032 (`update-v1.0.032`).

## 2026-11-09: Ghostty 1.4.0 through update

- Ghostty 1.4.0 is installed on RHEL through updater 1.0.029. The build uses
  the exact Zig release required by the signed `build.zig.zon` (Zig 0.17.0
  correction), a pinned zigimg commit, and verified source provenance.
- Docs corrected: the README now describes the Zig correction and the build
  receipt in updater 1.0.027. The remediation note is removed from this
  repository; the shared copy is in `000-0-workspace`.

## 2026-11-09: Correct font deployment status

- The FiraCode font change below is deployed. `update` (1.0.020 and later)
  applies it, and the installed Flatpak configuration matches
  `config.ghostty` (checked 2026-11-09).

## 2026-10-31: Primary font

- Change the primary font to FiraCode Nerd Font Mono per owner decision 2026-10-31.

## 2026-10-31: Update documentation scope

- Mark the Ghostty 1.3-era library table as historical and make compiler
  selection release-specific.
- Record the known Ghostty 1.4.0 Zig mismatch and link the current handover.
- Clarify when package authorization is needed and scope DNF/EPEL steps to RHEL.

## 2026-10-23: Updater 1.0.007

- Install mapped Ghostty build prerequisites through helper-gated APT or DNF repair.
- Add the canonical user Flathub remote only when it is absent. Preserve an
  existing remote and do not add operating-system package sources.
- Keep manual DNF setup as a valid first-setup route.
- Check the builder exit status and installed Ghostty version after signature
  verification. Error-prefixed output alone does not mean that the build failed.

## 2026-10-18: Documentation consistency review

- Route readers to the current core map and owning procedures.
- Clarify historical guidance and remove conflicting document copies where applicable.

## 2026-10-18: Shared instruction references

- Link shared workspace rules instead of repeating them in repository guides.
- Keep local commands, checks, and README diagrams.

## 2026-10-15: Final office update evidence

- Record the completed office update and current updater release.
- Preserve earlier results and the limits of native channel checks.

## 2026-10-15: Office toolset and Node.js LTS policy

- Record the office installation checks and their limits.
- Link the shared Node.js LTS target and the remaining rollout work.

## 2026-10-15: Adversarial update review

- Explain the expected `-dev+0000000` and `tip` labels for an official release
  source-tarball build.
- Record a future durable build receipt as a provenance improvement.

## 2026-10-15: Development tool checks

- Add the dotfiles doctor and installer stage before application updates.
- Document ownership, startup commands, sudo rules and the process diagram.
- Keep the full procedure in workspace and short guides in core READMEs.

## 2026-10-15: Updater 1.0.001

- Documented core repository sync before release and application checks.
- Documented local work restoration and the exception to commit/push delivery.
- Documented the updater release sequence through patch 999.


## [2026-10-15] — Updater maintenance

- Documented updater 1.0.0 (`update-v1.0.0`), its installed-file inventory,
  full vs command-only installation, release banner and `--version`.
- Documented runtime numeric-tag discovery, version evidence, per-tool failure
  isolation and the local updater freshness check owned by `000-0-ai`.

## [2026-10-11] — Agent pointer files and website artifact intent

### Changed

- `CLAUDE.md` and `GEMINI.md` are regular pointer files to `AGENTS.md`, not
  symlinks.
- Added `docs/website-artifact-intent.md` and
  `docs/website-artifact-remediation.md`. They do not change the
  configuration.

## [2026-10-11] — bash snippet renamed for ble.sh

### Changed

- Renamed `bashrc.d/ghostty.bash` to `bashrc.d/90-ghostty.sh`. bash replaces
  fish (000-0-dotfiles), and ble.sh attaches in `99-blesh-attach.sh`. The
  Ghostty snippet must load before that. Install it as
  `~/.bashrc.d/90-ghostty.sh` and remove the old `~/.bashrc.d/ghostty.bash`.

## [2026-10-11] — Flathub exception

### Changed

- README: Flathub is used only for the GNOME runtime and SDK of the Ghostty
  build. Other applications stay RPM packages. The owner confirmed this
  exception; the decision is in 000-0-dotfiles.

## [2026-10-11] — Core repository for Ghostty on RHEL 10

### Changed

- Renamed the repository from `000-222-ghostty-config-files` to
  `000-0-ghostty` and moved it to the core tier.
- Replaced the Ubuntu setup with the RHEL 10 setup. Ghostty is now the user
  Flatpak `com.mitchellh.ghostty`, built from the signed release with
  Ghostty's own manifest. The `update` command in 000-0-ai installs and
  rebuilds it.
- `config.ghostty`: the configuration for Ghostty 1.3 in the Flatpak. It uses
  the built-in `Catppuccin Mocha` theme and the `JetBrainsMono Nerd Font Mono`
  font from 000-0-dotfiles.

### Added

- `bashrc.d/ghostty.bash`: loads Ghostty's bash integration on the host,
  because the Flatpak cannot inject it.

### Removed

- The install and uninstall scripts, the font picker, the `dev` tmux
  function, and the fish, tmux and starship configuration. The shell is bash
  (000-0-dotfiles). The install command is in 000-0-ai.
- The old `.gitignore` rules for projects that are no longer in this
  repository.

Earlier history is in Git (`git log`).
