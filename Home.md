# Inline SQL Runner

Run supported SQL queries against MongoDB and SQL Server directly from Obsidian Markdown blocks. MongoDB queries compile to aggregation pipelines; SQL Server queries run as native T-SQL. Queries run only after you click the block's Run button.

## Documentation

- [[Getting Started]] — install the plugin, configure connections, and run a query.
- [[Use Cases]] — examples of pairing narrative notes with run-on-demand SQL.
- [[SQL Support]] — supported syntax and database-specific behavior.
- [[Security]] — credential handling, query safeguards, and limitations.
- [[Publishing and Maintenance]] — build and publish releases; maintain this Wiki.
- [[Releases]] — published versions and downloads.

## At a glance

- Configure a MongoDB or SQL Server connection in plugin settings.
- Set a note-wide connection with `sqlConnection` frontmatter, or override it per block.
- Choose a database and result limit on an individual SQL block.
- Saved database passwords are encrypted in a master-password-protected vault.

For installation and examples, start with [[Getting Started]]. This is a desktop-only prototype; use read-only database accounts.
