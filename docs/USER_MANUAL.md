# Public Project Overview

This document describes the public-facing workflow of BUYMA Price Manager.

Account-specific configuration, authentication setup, credentials, seller identifiers, and live operational procedures are intentionally not documented in this public repository guide. Keep such information in an approved private environment and never commit it to source control.

## General Workflow

1. Load the reference product information required for a comparison.
2. Validate the available fields and compare the reference prices.
3. Calculate proposed changes using the configured pricing rules.
4. Review the preview, validation results, and processing scope.
5. Confirm the operation in the trusted execution environment.
6. Review the run summary and item-level results.

## Safety and Traceability

- The application is designed around preview-before-execution.
- Individual and batch operations share validation and result-recording logic.
- Execution summaries are linked to item-level outcomes.
- Automated tests use mocked external responses and do not change live listings.

## Development and Tests

Install the project dependencies in a Python 3.11+ environment:

```bash
uv sync
```

Run the automated tests:

```bash
uv run pytest app/tests -q
```

For implementation details, start with the modules under `app/src/` and the tests under `app/tests/`.

## Private Operational Material

Do not add account identifiers, authentication tokens, passwords, private API endpoints, populated configuration files, or operational logs containing personal or account data to this public repository.
