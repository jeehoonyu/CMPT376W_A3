# LogLens

LogLens is a Python command-line tool that counts records in CSV log files. It can count all records in a file or filter them by log level (`INFO`, `WARN`, or `ERROR`).

LogLens is intended for undergraduate computing students and new technical interns who are familiar with CSV files and basic terminal commands.

The program processes files locally without uploading or modifying them. It counts log records but does not diagnose system failures or repair log files.

## Requirements

- Python 3.10 or newer.
- A CSV file with the required column headers.

## Quick start

If you are using LogLens for the first time, follow the [installation and setup guide](docs/INSTALL.md) to check your Python version, download the project files, and locate the repository root.

From the repository root, run the following command to count ERROR records in the sample file:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records instead, leave out the `--level` argument.

## Command-line options

| Argument | Description |
| --- | --- |
| `--file` | Required. Specifies the path to the CSV file. |
| `--level` | Optional. Filters records by `INFO`, `WARN`, or `ERROR`. |
| `--help` | Displays the available command-line options. |

To view the available options, run:

```bash
python loglens.py --help
```

## CSV input format

Your CSV file must contain the following column headers:

- `timestamp`
- `level`
- `message`

The column names must match exactly. When filtering records, use uppercase log levels.

Refer to the [sample CSV file](data/sample_logs.csv) for an example of the required format.

## Troubleshooting and support

If you have trouble running LogLens, see the [troubleshooting section](docs/INSTALL.md#troubleshooting) in the installation guide.

When reporting a problem, describe what happened and provide a small example with sensitive information removed or replaced. Do not share private log files in public GitHub issues.

