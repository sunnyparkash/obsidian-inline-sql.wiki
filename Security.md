# Security

Understand how credentials, query execution, and database output are handled before connecting a vault to a database.

## Password vault

Saved database passwords are encrypted with AES-GCM. The encryption key is derived from the master password using PBKDF2 and a random salt. A fresh random initialization vector is used for each encrypted credential. Only encrypted credential records and vault metadata are written to plugin settings.

The master password is not stored. You must unlock the vault after Obsidian restarts. If you forget the master password, saved database passwords cannot be recovered. The key exists in memory while unlocked; lock the vault from settings when finished.

> [!WARNING]
> Encryption at rest is not endpoint protection. A compromised computer, malicious plugin, or process inspecting Obsidian while the vault is unlocked may access credentials or query results.

## Database access

- Create a dedicated database account with read-only permissions.
- Use TLS for remote MongoDB. SQL Server transport encryption and certificate validation are enabled by default.
- Do not embed credentials in connection URIs, SQL blocks, YAML frontmatter, or notes.
- SQL Server's **Trust server certificate** option disables certificate identity validation; use it only for a certificate configuration you control and trust.

## Query execution

Queries run only after the user clicks **Run**. Writes and multiple statements are rejected. MongoDB receives a bounded aggregation pipeline; SQL Server gets a bounded `SELECT` through a server-side row cap. Timeouts are applied at the database-driver request level. The plugin does not log query text, database results, or errors to the console; query failures appear in the note.

MongoDB's bundled driver contains optional filesystem and process-launching code for TLS certificate files, OIDC token files, and automatic client-side encryption. This plugin rejects file-backed TLS URI options and OIDC authentication, and does not enable automatic encryption. Obsidian's automated review may still flag these optional driver capabilities in the bundle.

## Scope and limitations

This is a desktop-only community plugin prototype and has not undergone a security audit. SQL validation is defense in depth, not a replacement for database permissions. MongoDB null/missing-field semantics and BSON formatting have known limitations. See [[SQL Support]] for the current query subset.
