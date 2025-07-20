The PanSQL script compiler uses a file called `connectors.pansync` to describe the names and capabilities of the various connectors and data sources available to it.  This file should be located alongside the PanSQL executable.

This page attempts to provide a reference for the connectors and data sources provided by the Pansynchro framework, but the `connectors.pansync` file is the most authoritative source of truth for your scripts.  If you build a custom connector or data source, for example, you can add it to `connectors.pansync` and your scripts will be able to use it.

## Connectors:

| Name | Description |
|------|-------------|
| `Avro` | Avro data format |
| `Console` | Output data to the console (write-only, intended mainly for debug purposes) |
| `CSV` | CSV or similar (tab-delimited, pipe-delimited, etc) data format |
| `FileSystem` | Local filesystem metadata (read-only) |
| `Firebird` | Firebird SQL database |
| `HTML` | HTML data scraper (read-only) |
| `JSON` | JSON data format |
| `MSSQL` | Microsoft SQL Server database |
| `MySql` | MySQL (and compatible databases such as MariaDB) |
| `Parquet` | Parquet data format |
| `Postgres` | PostgreSQL database |
| `Snowflake` | Snowflake cloud database |
| `Sqlite` | SQLite database file |
| `'Text File (whole)'` | Unstructured text file, read as a single "row" containing the entire file |
| `'Text File (lines)'` | Unstructured text file, with each line read as an individual row |

## Data sources:

| Name | Description |
|------|-------------|
| `Http` | For reading arbitrary data from an HTTP connection |
| `Rest` | A slightly more sophisticated HTTP connection for REST API services |
| `Files` | Reads from and writes to files on disc or local network storage |
| `S3` | Reads from and writes to AWS (or API-compatible) S3 storage buckets |
| `GCP` | Reads from and writes to Google Cloud storage buckets |
| `ADLS` | Reads from and writes to Azure Data Lake Storage |