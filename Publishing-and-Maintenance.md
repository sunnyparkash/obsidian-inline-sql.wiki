# Publishing and Maintenance

## Publish a GitHub Release

1. Build the plugin with `npm install` and `npm run build`.
2. Use the generated files in `release/obsidian-sql-runner/` or the archive `release/obsidian-sql-runner.zip`.
3. Create a GitHub Release whose tag exactly matches the `version` in `manifest.json` (for example, `0.1.0`, without a `v` prefix).
4. Attach `main.js` and `manifest.json` as individual release assets. Attach `styles.css` when present. A ZIP containing these files at its root is also useful for manual installation.
5. Update the release version and release notes whenever the manifest version changes.

See [[Releases]] for published versions and their downloads.

## Submit to the Obsidian Community directory

The Community directory lets users find and install the plugin from within Obsidian. Before submitting, make sure the repository root contains `README.md`, `LICENSE`, and `manifest.json`. The plugin ID in `manifest.json` must be unique and must not contain `obsidian`.

Sign in to [community.obsidian.md](https://community.obsidian.md) with an Obsidian account, link the GitHub account that owns this repository, then use **Add a plugin or theme**. Address any automated review feedback before publishing the directory listing. See the [official submission guide](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin).

## Maintain this Wiki

The Wiki is stored in its own Git repository: `https://github.com/sunnyparkash/obsidian-inline-sql.wiki.git`. You can edit pages on GitHub or clone the Wiki repository, edit its Markdown files, and push the changes.

Keep the pages aligned with the implementation and `manifest.json`. In particular, update SQL support, security behavior, connection fields, and release instructions when the plugin changes. Don't describe a feature as supported until it is implemented and verified.

## Release checklist

- Confirm the release version matches `manifest.json`.
- Confirm the ZIP opens with the three plugin files at its root.
- Review the Wiki links and ensure documentation matches the release.
