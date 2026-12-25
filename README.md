# Chistiq Extension Pack

Install Workspai for VS Code in one step with Chistiq's official extension
pack. This pack is the entry point to Chistiq's developer tools and can grow as
more supported products become available for VS Code.

## Included extension

| Product | Marketplace ID | Marketplace publisher | What it provides |
| --- | --- | --- | --- |
| Workspai – AI Coding Agent & Workspace Intelligence | [`rapidkit.rapidkit-vscode`](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) | RapidKit | AI-assisted coding and Workspace Intelligence in VS Code. |

Workspai keeps its existing RapidKit Marketplace identity and is installed by
that exact ID. The pack does not copy, rebrand, or replace its runtime. Workspai
provides its own commands, views, and Activity Bar icon. VS Code manages the
member extension independently from this pack.

VS Code publisher trust also applies to the publishers of extensions included
in a pack. Review the [Workspai Marketplace listing](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode)
and [VS Code extension security guidance](https://code.visualstudio.com/docs/configure/extensions/extension-runtime-security)
before installing.

## Install

Search for **Chistiq Extension Pack** in the VS Code Extensions view, or run:

```bash
code --install-extension chistiq.chistiq-extension-pack
```

VS Code installs the listed Marketplace extensions with the pack. An already
installed member remains the same extension under its existing publisher.

## Workspai CLI

The Workspai VS Code extension includes a pinned CLI runtime for its own
features. The pack cannot install a standalone CLI: VS Code's `extensionPack`
manifest field accepts Marketplace extension IDs. If you also want the CLI in
your terminal, install it separately with `npm install -g workspai` and see the
[Workspai npm package](https://www.npmjs.com/package/workspai).

## Package locally

```bash
corepack npm run package
```

This is a manifest-only Extension Pack. The `extensionPack` list in
`package.json` is the source of truth for included extensions. Add a future
member only after confirming its Marketplace ID, support owner, and clear value
as part of the Chistiq collection.
