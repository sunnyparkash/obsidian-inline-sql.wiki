# Getting Started

Install the plugin, configure a password vault and database connection, then run a query from a note.

## Requirements

- Obsidian Desktop 1.16.1 or later. Mobile is not supported.
- A MongoDB or Microsoft SQL Server instance reachable from your computer.
- A database account with read-only access is strongly recommended.

## Install from a release

1. From the [GitHub Releases page](https://github.com/sunnyparkash/obsidian-inline-sql/releases), download `main.js`, `manifest.json`, and `styles.css` from the latest release.
2. Copy the three files into `<vault>/.obsidian/plugins/inline-sql/`. Create that folder if needed.
3. In Obsidian, open **Settings → Community plugins**, refresh installed plugins if needed, and enable **Inline SQL Runner**.

The plugin folder should contain:

```text
<vault>/.obsidian/plugins/inline-sql/
├── main.js
├── manifest.json
└── styles.css
```

## Configure a connection

### Password vault

In plugin settings, choose **Set master password**. Use at least 12 characters. The master password is not stored. Unlock the vault after Obsidian restarts to use saved database passwords. If you lose the master password, saved passwords cannot be recovered.

### MongoDB

Choose **Add MongoDB**. Enter a name, a URI without username or password, and separate username/password fields. Leave the default database blank to set `db=` on each query. TLS is optional in the connection form; keep certificate validation enabled.

| Deployment | URI example |
| --- | --- |
| Local | `mongodb://localhost:27017` |
| Remote host | `mongodb://db.example.com:27017` |
| Atlas | `mongodb+srv://cluster0.example.mongodb.net` |

### Microsoft SQL Server

Choose **Add SQL Server**. Enter the server host, TCP port (usually `1433`), optional default database, SQL login username, and password. The driver uses encrypted transport and validates the server certificate by default. Only enable **Trust server certificate** when you understand and trust the certificate configuration.

For either database type, use **Test connection** before saving. Passwords are encrypted with the password vault when saved.

## Choose a connection

Set a note-wide default connection in YAML frontmatter:

```yaml
---
sqlConnection: analytics
---
```

A block can choose a different connection or database. Block settings take precedence over note frontmatter for the connection; the connection's configured default database is used if `db=` is omitted.

````markdown
```sql connection=reporting db=directory maxRows=100
SELECT TOP (100) name
FROM dbo.Users;
```
````

## Run a query

For MongoDB, write a query from the supported SQL subset:

````markdown
```sql connection=analytics db=store
SELECT customerName, status
FROM customers
WHERE status = 'Active'
ORDER BY customerName
LIMIT 100;
```
````

For SQL Server, write native T-SQL:

````markdown
```sql connection=reporting db=Sales
SELECT TOP (100) CustomerName, Status
FROM dbo.Customers
WHERE Status = 'Active'
ORDER BY CustomerName;
```
````

Click **Run query**. Results appear below the block. Supported block attributes are `connection`, `db`, `id`, `result`, `timeout`, and `maxRows`. Unknown attributes are reported in the block status. See [[SQL Support]] for details.

## Debugging

Turn on **Debug mode** in plugin settings, then open Developer Tools (`Ctrl`+`Shift`+`I`) and select the Console. Logs show source SQL, the MongoDB pipeline or dispatched SQL Server query, target database, timing, and returned rows.

> [!WARNING]
> Debug logs may include sensitive data. Query literals and result rows are printed to the console. Turn Debug mode off when you finish troubleshooting.
