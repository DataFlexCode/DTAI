# DFSQL

`AppSrc/DFSQL.src` is a DataFlex 25.0 command line utility for connecting an existing SQL Server table or view to a DataFlex workspace. Compile it with the workspace's DataFlex compiler:

```powershell
& 'C:\Program Files\DataFlex 25.0\Bin\DfCompConsole.exe' 'C:\Workspaces\Libraries\DTAI\AppSrc\DFSQL.src' -x 'C:\Workspaces\Libraries\DTAI\DTAi.sws'
```

Run Sean Bamforth's Consolify utility to convert it to a console application after compile.
https://github.com/seanbamforth/Consolify

Run it with:

```text
DFSQL.exe <workspace.ws> <connection-id|connection-string> <database> <table-or-view> [schema] [after-file-number] [logical-name] [--view]
```


For example:

```powershell
& '.\Programs\DFSQL.exe' '.\Programs\Config.ws' DTAI DTAI SalesOrders dbo 100 SalesOrders
& '.\Programs\DFSQL.exe' '.\Programs\Config.ws' DTAI DTAI SalesSummary dbo 100 SalesSummary
```

`schema` defaults to `dbo`, and `after-file-number` defaults to `0`. The first empty filelist entry strictly after that number is selected. `logical-name` defaults to the SQL object name. DFSQL detects tables and views from SQL Server metadata, so `--view` is optional. If supplied for a table, it is rejected. A view's generated DD rejects save and delete requests. A view must expose a stable unique identifier column usable by the DataFlex SQL driver.

The connection argument may be a managed Connection ID in the workspace's `DFConnId.ini` or a complete MSSQLDRV server string such as `SERVER=localhost;DATABASE=MyDb;Trusted_Connection=yes`. When using an ID, `database` must match its configured database. If a raw server string has no `DATABASE=` part, DFSQL adds one from the database argument. The database argument is the SQL catalog; the INT file's `DATABASE_NAME` is the SQL table or view name, as required by DataFlex.

For a managed Connection ID, DFSQL reads the target workspace's `AppSrcPath` from its `.ws` file. If `LoginEncryptionKey.inc` exists there, DFSQL loads its `Set psEncryptPassword to "..."` assignment into the login encryption object before registering connections. If the file is absent, the compiled key remains in use. A present file without a valid assignment causes DFSQL to stop without printing the key.

DFSQL writes `<logical-name>.int` and `<logical-name>.fd` in `Data`, a second FD in `DDSrc` for compilation, `c<logical-name>DataDictionary.dd` in `DDSrc`, and a `DDClassList.xml` registration. It uses the DataFlex SQL driver to open the object before generating FD content, so fields and server index names come from the actual SQL schema. If no physical `RECNUM` column is present, it writes `RECNUM_TABLE NO`. For tables with `RECNUM`, it maps server index 0 by name; other server indexes are mapped after it. For views with `RECNUM`, it defines a one-segment client index 0 on that column. Otherwise, a view gets a one-segment client index on the first field named `id`, `identifier`, or ending in `_id`, `_num`, or `_number`. The chosen view field must actually be unique; DFSQL cannot prove that from its name. If no matching field exists, DFSQL fails. It refuses to overwrite existing generated files or reuse an existing logical name.

DFSQL prints a progress line after each completed step: opening the workspace and SQL object, loading a workspace login key when present, registering managed connections, creating and validating the INT, mapping indexes, adding the filelist entry, generating both FD files and the DD, and updating `DDClassList.xml`. These progress lines omit connection strings and encryption keys.

Run on a backed-up workspace. A SQL connection failure or unsupported schema may leave the newly written INT file; remove it before retrying. A later file generation or XML write failure may leave a partial registration that needs manual cleanup. The utility does not create or modify the SQL object itself.
