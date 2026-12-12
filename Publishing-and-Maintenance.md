# Publishing and Maintenance

## Publish a GitHub Release

1. Update `manifest.json` and `release.md`; the release tag must exactly match the manifest version (for example, `0.1.4`, without a `v` prefix).
2. Commit and push the source and matching version tag.
3. The `.github/workflows/release.yml` workflow runs the type-check and tests, builds the plugin, generates GitHub artifact attestations, and creates the release.
4. The release contains only `main.js`, `manifest.json`, and `styles.css` when present. Do not attach ZIP archives or other unsupported files.
5. Verify the workflow succeeds and the release assets have attestations before submitting or announcing the release.

See [[Releases]] for published versions and their downloads.

## Submit to the Obsidian Community directory

The Community directory lets users find and install the plugin from within Obsidian. Before submitting, make sure the repository root contains `README.md`, `LICENSE`, and `manifest.json`. The plugin ID in `manifest.json` must be unique and must not contain `obsidian`.

Sign in to [community.obsidian.md](https://community.obsidian.md) with an Obsidian account, link the GitHub account that owns this repository, then use **Add a plugin or theme**. Address any automated review feedback before publishing the directory listing. See the [official submission guide](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin).

## Maintain this Wiki

The Wiki is stored in its own Git repository: `https://github.com/sunnyparkash/obsidian-inline-sql.wiki.git`. You can edit pages on GitHub or clone the Wiki repository, edit its Markdown files, and push the changes.

Keep the pages aligned with the implementation and `manifest.json`. In particular, update SQL support, security behavior, connection fields, and release instructions when the plugin changes. Don't describe a feature as supported until it is implemented and verified.

## Release checklist

- Confirm the release tag matches `manifest.json`.
- Confirm the release has only the supported individual plugin assets.
- Confirm GitHub Actions generated artifact attestations for the release assets.
- Review the Wiki links and ensure documentation matches the release.
