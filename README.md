# BUYMA Price Manager

[한국어 문서](README.ko.md)

A Python desktop automation tool for comparing product prices, calculating rule-based change proposals, reviewing changes before execution, and keeping an execution history.

The project focuses on making repetitive product-management tasks reviewable and traceable rather than applying changes immediately.

## Features

- Collects reference product information and compares prices.
- Calculates proposed changes using configurable pricing rules.
- Shows a preview of proposed changes and validation results before execution.
- Supports individual and batch processing workflows.
- Records run-level summaries and item-level outcomes.
- Includes scheduling support and Windows executable packaging.

## Workflow

```text
Reference data collection
          |
          v
Price comparison and validation
          |
          v
Rule-based proposal calculation
          |
          v
Preview and user review
          |
          v
Confirmed processing
          |
          v
Execution history and result report
```

## Technical Design

- **Collection and integration:** Python modules organise reference data and connect the application workflow to external services.
- **Pricing logic:** Configurable rules are separated from collection and reporting, making the calculation easier to test.
- **Execution control:** A preview step is used before processing individual or multiple items.
- **History:** A run summary is linked with per-item results to make outcomes easier to inspect.
- **Packaging:** The project includes scheduling and Windows executable build support.

## Technology

- Python 3.11+
- Playwright
- pandas
- gspread
- FastAPI and Uvicorn
- PyYAML
- uv and pytest

## Development Setup

The repository contains an example configuration and automated tests. Account-specific setup, authentication material, and live-operation instructions are intentionally excluded from this public overview.

Install dependencies:

```bash
uv sync
```

Run the automated tests:

```bash
uv run pytest app/tests -q
```

The tests use mocked external responses and do not modify live listings.

## Repository Structure

```text
buyma_price_manager.py       Interactive application entry point
buyma_price_scheduler.py     Scheduled execution entry point
app/                         Pricing, collection, reporting, and scheduler modules
app/tests/                   Automated tests
docs/                        Public project and build documentation
```

## Project Takeaways

This project provided practical experience designing a controlled automation workflow. The key engineering considerations were separating collection from calculation, validating proposed changes, handling individual and batch processing consistently, and keeping execution results traceable.
