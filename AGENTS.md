# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md



## Repository-specific

### Purpose

This formula installs the Firefox browser on Linux and Windows. On Linux, `firefox-browser.package` installs the package named by `pkg:name`, plus `pkg_launcher:name` (`firefox-x11`) on RedHat-family systems. On Windows, it downloads the installer from `pkg:install_uri` to `C:/temp/firefox-setup.exe` and runs it silently. `parameters/os_family/Windows.yaml.jinja` sets `pkg:install_uri` and `pkg:uninstaller` by `cpuarch`. The state reads the pillar key `firefox-browser:lookup:installer_uri_win` first and falls back to `pkg:install_uri`. The main states are `firefox-browser` (includes only `.package`) and `firefox-browser.clean` (includes only `.package.clean`). CI tests Linux on AlmaLinux 8 and 9, and Windows on `windows-2019`, `windows-2022`, and `windows-2025`.

### Formula-specific files

- `firefox-browser/package/lin_install.sls`, `lin_clean.sls`, `win_install.sls`, and `win_clean.sls`: the Linux and Windows steps. `install.sls` and `clean.sls` in that directory choose between them by `grains.kernel`.
- `firefox-browser/_mapdata/`: the `firefox-browser._mapdata` state writes the loaded map data to `/tmp/salt_mapdata_dump.yaml` (`/temp/salt_mapdata_dump.yaml` on Windows). `firefox-browser/init.sls` does not include it.
