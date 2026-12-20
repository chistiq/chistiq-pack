# Repository instructions

This repository contains Chistiq's VS Code Extension Pack, not an implementation
of any included product extension.

- Keep `chistiq.chistiq-extension-pack` as the pack identity.
- Manage included Marketplace extensions only through `package.json`'s
  `extensionPack` list.
- Preserve exact Marketplace IDs for each independently installable member.
- Keep runtime code, commands, views, and bundled tools in their member
  extensions. This pack contributes no Activity Bar view.
- Keep README claims aligned with the actual installed members; Workspai is the
  current member, and additional Chistiq extensions may be added later.
- Use a unique repository URL for this pack. Do not reuse the runtime extension's
  Marketplace repository URL.
- Update the package version and CHANGELOG together when publishing pack changes.
