# Contributing to nullzone-test

## Development Setup

```bash
git clone https://github.com/nullzone-test/nullzone-test.git
cd nullzone-test
pip install -e ".[dev]"
```

## Running Tests

```bash
pytest tests/ -v
```

## Code Style

- We use `black` for formatting and `ruff` for linting
- Type hints are encouraged
- Docstrings for all public methods

## Pull Requests

1. Fork the repo
2. Create a feature branch
3. Add tests for new functionality
4. Run the test suite
5. Submit a PR with a clear description

## Reporting Issues

Please include:
- nullzone-test version (`nullzone --version`)
- Python version
- Snowflake connector version
- Full error output / stack trace
- Config file (redact connection details)
