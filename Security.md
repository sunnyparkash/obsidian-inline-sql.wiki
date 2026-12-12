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

Queries run only after the user clicks **Run**. Writes and multiple statements are rejected. MongoDB receives a bounded aggregation pipeline; SQL Server gets a bounded `SELECT` through a server-side row cap. Timeouts are applied at the database-driver request level.

## Debug logs

Debug mode logs source SQL, the generated MongoDB pipeline or dispatched SQL Server statement, and query results to the Developer Tools console. Logs can include identifiers, literal values, personal data, and full result documents. Keep debug mode off during normal use and clear or avoid sharing logs that contain sensitive data.

## Scope and limitations

This is a desktop-only community plugin prototype and has not undergone a security audit. SQL validation is defense in depth, not a replacement for database permissions. MongoDB null/missing-field semantics and BSON formatting have known limitations. See [[SQL Support]] for the current query subset.
