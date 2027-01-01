# cintel-05-drift-detection

[![EPIC Workflows](https://img.shields.io/badge/EPIC--Workflows-epic-green)](https://professional-analytics.github.io/epic/)
[![Python 3.14](https://img.shields.io/badge/python-3.14%2B-blue?logo=python)](pyproject.toml)
[![CI](https://github.com/denisecase/cintel-05-drift-detection/actions/workflows/ci-python-zensical.yml/badge.svg)](https://github.com/denisecase/cintel-05-drift-detection/actions/workflows/ci-python-zensical.yml)
[![Documentation](https://img.shields.io/badge/docs-site-blue?logo=github)](https://denisecase.github.io/cintel-05-drift-detection/)

[![uv managed](https://img.shields.io/badge/uv-managed-DE5FE9)](https://docs.astral.sh/uv/)
[![ty type checked](https://img.shields.io/badge/ty-type_checked-2F80ED)](https://docs.astral.sh/ty/)
[![Zensical docs](https://img.shields.io/badge/Zensical-docs-purple)](https://zensical.org/)
[![MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

> Detect changes in system behavior by comparing current and reference data.

## Project Overview

Author: Denise Case

Date: 2026 October

This project introduces drift detection.

The goal is to compare current measurements against a reference period
and identify changes that exceed defined thresholds.

The project is configured in
[pyproject.toml](pyproject.toml).

## Data

The example uses two datasets from `data/`:

- **Reference data** - measurements representing earlier system behavior.
- **Current data** - measurements representing a more recent period.

Both datasets include:

- `requests` - number of requests handled.
- `errors` - number of failed requests.
- `total_latency_ms` - total response time in milliseconds.

## Approach

The pipeline uses Polars to:

1. Calculate summary statistics for both periods.
2. Calculate differences between reference and current averages.
3. Compare the differences against drift thresholds.
4. Record which measurements indicate drift.

Explore these project components:

- [pyproject.toml](pyproject.toml) - project configuration and dependencies.
- [src/cintel/drift_detector.py](src/cintel/drift_detector.py) - drift detection pipeline.
- [data/](data/) - reference and current measurements.
- [artifacts/](artifacts/) - generated comparisons.
- [tests/](tests/) - automated tests.
- [.github/workflows/](.github/workflows/) - automated checks and documentation deployment.
- [docs/](docs/) - project documentation.

## Get Started

1. Complete [Setup](https://professional-analytics.github.io/setup/).
2. Follow the [EPIC Workflows](https://professional-analytics.github.io/epic/).
3. See the [Project Instructions](./docs/project-instructions.md) for this project.

For a short list of commands, see [CONTRIBUTING.md](./CONTRIBUTING.md).

## Run the Project

From a VS Code terminal in the project root:

```shell
uv run python -m cintel.drift_detector
```

## Run the Reactive App

From a VS Code terminal in the project root
(hit CTRL + c to quit):

```shell
uv run marimo run src/cintel/app.py
```

## Results

The pipeline produces:

- `artifacts/drift_summary.csv` - summary comparisons and drift flags.
- `artifacts/drift_summary_long.csv` - comparison results in a longer format.
- `artifacts/drift_stats.csv` - statistical comparison of error rates

Review the differences and drift flags.
Consider whether the selected thresholds are appropriate
for the monitored system.

Successful execution produces a terminal message:

```shell
========================
Pipeline executed successfully!
========================
```

A `project.log` file is created in the project root.

This confirms that the Python pipeline executes
and the logging system works.

## Verification

Run the automated tests:

```shell
uv run python -m pytest
```

## Project Documentation

The [hosted documentation site](https://denisecase.github.io/cintel-05-drift-detection/)
is published using Zensical and GitHub Pages.

The documentation site is used to present the project report,
covering such sections as data, methods, results, visualizations,
interpretation, and conclusions.

## CI/CD and GitHub Actions

This project includes continuous integration and continuous deployment (CI/CD)
to check project files and publish the docs.
GitHub Actions include:

- [CI: Python and Documentation Checks](https://github.com/denisecase/cintel-05-drift-detection/actions/workflows/ci-python-zensical.yml)
- [CD: Documentation Deployment](https://github.com/denisecase/cintel-05-drift-detection/actions/workflows/deploy-zensical.yml)

## Developer Reference

For the commands used to set up, check, and save this project,
see [CONTRIBUTING.md](CONTRIBUTING.md).

## Developer Notes

- Use the **UP ARROW** and **DOWN ARROW** in the terminal to scroll through past commands.
- Use `CTRL+f` to find (and replace) text within a file.

## Developer Tools

This project uses professional Python tools to support development,
testing, documentation, and code quality.

- [uv](https://docs.astral.sh/uv/) - Python environments and dependencies.
- [Ruff](https://docs.astral.sh/ruff/) - Python linting and formatting, configured in [.ruff.toml](.ruff.toml).
- [ty](https://docs.astral.sh/ty/) - Python type checking.
- [pytest](https://docs.pytest.org/) - automated Python testing, configured in [.pytest.toml](.pytest.toml).
- [prek](https://prek.j178.dev/) - Git hooks and automated checks, configured in [prek.toml](prek.toml).
- [Zensical](https://zensical.org/) - project documentation, configured in [zensical.toml](zensical.toml).

## Links

- [Hosted Documentation](https://denisecase.github.io/cintel-05-drift-detection/)
- [EPIC Workflows](https://professional-analytics.github.io/epic/)
- [Citation](CITATION.cff)
- [License](LICENSE)
