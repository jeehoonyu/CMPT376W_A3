# LogLens installation and setup guide

This guide explains how to set up LogLens and run it for the first time. You should be familiar with basic CSV files and how to use a terminal.

## Before you start

LogLens requires Python 3.10 or newer. Open a terminal and check your Python version:

```bash
python --version
```

Depending on your computer, you may need to use `python3` or `py` instead. Make sure the launcher you use runs Python 3.10 or newer.

The examples in this guide use `python`. Replace it with `python3` or `py` if necessary.

LogLens uses only the Python standard library, so you do not need to install any additional packages using `pip`.

## Download the project files

1. Open the LogLens GitHub repository, select **Code**, and then select **Download ZIP**.
2. Extract the ZIP file to a folder on your computer.

Open a terminal and navigate to the extracted project folder using `cd`.

Before running the program, make sure you are in the repository root. This is the folder containing `loglens.py` and the `data/` directory.

## Run the sample file

The repository includes a sample CSV file that you can use to check whether LogLens runs correctly.

First, count all records in the sample file:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

Next, count only the ERROR records:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

If your results match these outputs, LogLens is working with the provided sample file.

## Use your own CSV file

Before running LogLens on your own file, check that the CSV contains these exact column headers:

- `timestamp`
- `level`
- `message`

See the [sample CSV file](../data/sample_logs.csv) if you are unsure about the format.

For example, if you have a file named `mylog.csv` in the repository root, run:

```bash
python loglens.py --file mylog.csv
```

To count only WARN records, run:

```bash
python loglens.py --file mylog.csv --level WARN
```

The `--file` argument is required, while `--level` is optional. The accepted filter values are `INFO`, `WARN`, and `ERROR`, written in uppercase.

If your CSV file is stored in another folder, provide its correct path using `--file`. Use quotation marks around the path if it contains spaces.

LogLens reads the file locally without uploading or modifying its contents.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Python command is not recognized | Try `python3` or `py`. Check that the Python version is 3.10 or newer. |
| File not found | Check that you are in the repository root and that the path supplied to `--file` is correct. |
| Missing CSV columns | Check that the header row contains `timestamp`, `level`, and `message`. |
| Invalid log level | Make sure the filter value is `INFO`, `WARN`, or `ERROR`, written in uppercase. |

To check the available command-line options, run:

```bash
python loglens.py --help
```

### Reporting a problem

If the problem continues, you can open a GitHub issue. Include the following information:

- The command you ran, with any sensitive file paths removed.
- Your Python version.
- The result you expected.
- The actual result or error message, with sensitive details removed.

If a CSV example is needed, provide a small sample with made-up or sanitized values. Do not attach your original private log file to a public issue.

For a project overview and quick usage example, return to the [README](../README.md).

