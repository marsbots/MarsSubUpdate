# MARSUB extensions publishing

This directory holds the manifest the MARSUB Setup **Extensions → STORE** tab
reads (merged with the BlueOS Bazaar list by the PC/Pi servers).

## How to publish an extension

1. Build a ZIP whose root contains `extension.json` plus the payload files.
   `extension.json` fields: `name`, `title`, `description`, `version`, `icon`,
   `install_dir` (must be under `/home/pi`), optional `base_port`,
   `services` (`[{name, exec, workdir}]`, `{dir}` is replaced with the install
   dir) and optional `camera` (`{name, sourceName, path, port, width, height,
   fps}`).
2. Upload the ZIP to a **prerelease** GitHub release in this repo
   (e.g. tag `extensions-2`). It must stay a prerelease: a normal release
   would become the app updater's latest feed and break `latest.yml` lookup.
3. Add/extend an entry in `manifest.json`: `identifier`, `name`,
   `description`, `zip` (the release download URL), and `versions` keyed by
   version tag with `company.name`, `type` and `permissions`.
4. Commit and push `manifest.json` to `main`. The PC app and the Pi cache the
   merged store for 24 h (Setup → Extensions → Refresh forces a refetch).

Installed extensions can also be uploaded manually as ZIP files from the
Setup UI (INSTALLED tab, **Upload ZIP**) — that path is for vehicles without
internet access.
