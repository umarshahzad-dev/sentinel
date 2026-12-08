# Sentinel

A Python-based DevOps pipeline and log monitoring tool. Sentinel scans directories of `.log` files, parses log entries by severity level, and produces aggregated statistics — counts per level, unique messages, most frequent errors, and recent activity.

Built as a learning project that grows milestone by milestone toward a production-ready, installable CLI + web dashboard.

---

## Features (current — v0.1)

- Recursively discovers all `.log` files under a folder
- Parses each line into a structured `LogEntry` with level and message
- Aggregates counts by level (`INFO`, `WARNING`, `ERROR`, `DEBUG`, `UNKNOWN`)
- Computes statistics: unique messages per level, most frequent messages, recent entries
- Clean, object-oriented architecture (`LogEntry` → `LogFile` → `LogAnalyzer` → `LogStats`)

## Features (planned)

- [ ] Robust level detection (first-token parsing, not keyword-in-line)
- [ ] `argparse` CLI with `--level`, `--top`, `--help` flags
- [ ] Streaming log reader (no full-file load into memory)
- [ ] Custom data structures for analytics (BST, heap) — fast percentile & top-N queries
- [ ] Async + multiprocessing ingestion for large log sets
- [ ] FastAPI REST API + HTML dashboard
- [ ] `pytest` test suite, `tox` matrix, `Sphinx` docs
- [ ] Installable via `pip install sentinel` (pyproject.toml)
- [ ] CI/CD via GitHub Actions

---

## Project structure

```
sentinel/
├── sentinel/
│   ├── __init__.py
│   ├── log_entry.py      # Parses one line → LogEntry(level, message)
│   ├── log_file.py       # Reads one file → list of LogEntry
│   ├── log_analyzer.py   # Walks folder → aggregates all LogFile objects
│   ├── log_stats.py      # Computes stats over LogEntry list
│   └── main.py           # CLI entry point
├── logs/                 # Sample log files for testing
│   ├── app.log
│   ├── server.log
│   └── subfolder/
│       └── debug.log
├── tests/                # (coming soon)
├── pyproject.toml        # (coming soon)
└── README.md
```

---

## Usage

> **Note:** as of v0.1, the tool is run from source. Installable packaging is on the roadmap.

### Run against a folder of logs

```bash
python -m sentinel.main logs/
```

### Sample output

```
Analyzing folder: logs
Found 3 log files
Total lines scanned: 15
Counts by level:
    DEBUG: 1
    ERROR: 4
    INFO: 6
    UNKNOWN: 0
    WARNING: 4
```

### Use the classes directly (Python REPL)

```python
from pathlib import Path
from sentinel import LogAnalyzer, LogStats

analyzer = LogAnalyzer(Path("logs"))
stats = LogStats(analyzer.log_files[0].entries)

print(stats.summary())
print(stats.summary("ERROR"))
print(stats.most_frequent_messages("ERROR", n=3))
```

---

## Requirements

- Python 3.9+
- No third-party dependencies (standard library only)

---

## Roadmap

| Milestone | Goal | Status |
|---|---|---|
| 0 | CLI skeleton + log parser | ✅ Done |
| 1 | OOP data model (`LogEntry`, `LogFile`, `LogAnalyzer`, `LogStats`) | 🚧 In progress |
| 2 | Advanced DSA — BST, recursion, sorting, heap | ⏳ |
| 3 | Functional Python — decorators, generators, regex, context managers | ⏳ |
| 4 | Async + multiprocessing ingestion | ⏳ |
| 5 | Packaging, typing, Pydantic, linting (`ruff`, `black`, `mypy`) | ⏳ |
| 6 | FastAPI API + dashboard | ⏳ |
| 7 | Testing — `pytest`, `unittest`, `doctest`, `tox` | ⏳ |
| 8 | Sphinx docs + final polish | ⏳ |

---
