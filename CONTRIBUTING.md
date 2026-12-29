# Contributing to Marlin

Thank you for your interest in contributing to Marlin (`marlin-kv`).

## Development setup

```bash
git clone https://github.com/simeronAI/marlin.git
cd marlin
pip install -e .
python -m unittest discover -s tests -v
```

## Pull requests

1. Keep changes focused and include unit tests under `tests/` for any new KV projection or prefix-injection primitive.
2. Run `python -m unittest discover -s tests -v` before opening a pull request.
3. For benchmark or evaluation changes, attach the raw JSON output file and exact command flags so numbers stay reproducible.

## Reporting issues

Open a GitHub issue with your Python version, PyTorch or `llama.cpp` build version, hardware, and a minimal reproduction snippet.
