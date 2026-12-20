# Chistiq Extension Pack

Install a curated collection of Chistiq extensions in Visual Studio Code. The
pack installs its listed extensions together and can grow as Chistiq publishes
additional products for VS Code.

## Current member

- `rapidkit.rapidkit-vscode` — Workspai – AI Coding Agent & Workspace Intelligence

Workspai is the first member of this pack. Its existing Marketplace identity is
published by RapidKit. The pack adds that extension through its Marketplace ID;
it does not copy or replace the Workspai runtime. Workspai provides its own
views and Activity Bar icon.

## Install

After publication, search for **Chistiq Extension Pack** in the VS Code
Extensions view and install it. VS Code installs the pack's listed extensions
along with it. An already installed member remains the same Marketplace
extension.

## Package locally

```bash
corepack npm run package
```

This is a manifest-only Extension Pack. The `extensionPack` list in
`package.json` is the source of truth for included extensions. Add future
Chistiq products there after confirming each Marketplace ID and its role in the
pack.
