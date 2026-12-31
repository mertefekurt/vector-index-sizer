# vector-index-sizer

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check vector-index-sizer`. This repository is archived.

Estimate vector index footprint and flag capacity risks from planning notes.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `huge-document-count` | high | Document count is very large | Estimate shard count, cost, and ingestion window |
| `large-dimensions` | medium | Embedding dimension is large | Consider smaller embeddings or compression |
| `no-compression` | low | Compression is not configured | Evaluate quantization or scalar compression |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/vector-index-sizer.git
cd vector-index-sizer
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
documents 10000000 dimensions 3072 replicas 3 compression none
```

```bash
vector-index-sizer examples/sample.txt
```

```text
# vector-index-sizer report

- risk level: **high**
- score: `9`
- records scanned: `1`

## Findings

- **high** `huge-document-count` in `line:1`: document count is very large
  - next: Estimate shard count, cost, and ingestion window.
- **medium** `large-dimensions` in `line:1`: embedding dimension is large
  - next: Consider smaller embeddings or compression.
- **low** `no-compression` in `line:1`: compression is not configured
  - next: Evaluate quantization or scalar compression.
```

A record that passes every check looks like this:

```text
documents 100000 dimensions 768 replicas 1 compression scalar
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/vector_index_sizer/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
