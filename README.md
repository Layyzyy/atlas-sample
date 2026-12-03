# ATLAS sample repository

A small Python repository for exercising ATLAS code reviews.

This snapshot intentionally contains an off-by-one defect: `inclusive_range(stop)` excludes the documented inclusive endpoint. Its contract tests expose that defect. It is an authored test fixture, and results on it do not measure general code review accuracy.

Run the contract tests with Python 3.11 or later and pytest:

```sh
python -m pip install pytest
python -m pytest -q
```

One contract test is expected to fail in this initial snapshot. GitHub pull-request reviews require a pull request with a meaningful base/head change; the initial commit alone is not a pull request.
