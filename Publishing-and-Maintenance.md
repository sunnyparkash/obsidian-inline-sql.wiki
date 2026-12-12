# Publishing and Maintenance

## Publish a GitHub Release

1. Build the plugin with `npm install` and `npm run build`.
2. Use the generated files in `release/obsidian-sql-runner/` or the archive `release/obsidian-sql-runner.zip`.
3. Create a GitHub Release for the version in `manifest.json`.
4. Attach `obsidian-sql-runner.zip` as a release asset. It must contain `main.js`, `manifest.json`, and `styles.css` at the ZIP root.
5. Update the release version and release notes whenever the manifest version changes.

See [[Releases]] for published versions and their downloads.

## Maintain this Wiki

The Wiki is stored in its own Git repository: `https://github.com/sunnyparkash/obsidian-inline-sql.wiki.git`. You can edit pages on GitHub or clone the Wiki repository, edit its Markdown files, and push the changes.

Keep the pages aligned with the implementation and `manifest.json`. In particular, update SQL support, security behavior, connection fields, and release instructions when the plugin changes. Don't describe a feature as supported until it is implemented and verified.

## Release checklist

- Confirm the release version matches `manifest.json`.
- Confirm the ZIP opens with the three plugin files at its root.
- Review the Wiki links and ensure documentation matches the release.
