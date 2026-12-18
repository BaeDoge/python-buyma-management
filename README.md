# BUYMA Price Manager

A Python application that compares competitor prices on BUYMA and prepares controlled price updates for eligible BestShip listings.

## Features

- Reads competitor product URLs from Google Sheets
- Compares listed prices and calculates a target price using configurable rules
- Previews proposed changes before applying them
- Supports single-product and bulk update workflows through the BUYMA Personal Shopper Product API
- Stores one summary row per execution and one detail row per product, linked by a readable daily sequence ID
- Provides a scheduler and Windows executable builds

## Workflow

![BUYMA Price Manager workflow](docs/diagrams/price-manager-workflow.svg)

The application is preview-first: it calculates the candidate price and checks the maximum permitted change before the user confirms a single or bulk update. Execution summary and per-product details are written to the configured Google Sheets history.

## How pricing is controlled

The price rules are configured in config.yaml:

    app:
      price:
        delta: 10
        max_change: 50

- delta: the amount to undercut the competitor's lowest price
- max_change: the maximum reduction allowed in one run

The interactive workflow starts with a preview. Actual updates require confirmation. Time-sale products are handled according to the configured option.

The example configuration identifies the BestShip seller by seller ID and name. The collector checks the seller ID first and uses the seller name as a fallback when the ID is unavailable. A single-product test searches for the requested product ID and stops if the product is missing or does not belong to the configured seller.

Before an actual update, the application retrieves the latest seller-side product data and validates required Product API fields, the product ID, listing status, price, images, shipping details, options, and variants. It does not invent missing fields. The default configuration excludes time-sale listings; displayed-price differences are checked against the seller-side price before an update is considered.

A successful HTTP 201 response with a request_uid means the Product API accepted the request. BUYMA processes the update asynchronously, so this response does not prove that the final price has appeared on the listing. The execution report records the request information for follow-up verification.

## Requirements

- Windows
- Python 3.11
- uv
- BUYMA API credentials
- Google service-account credentials and access to the target spreadsheet

## Setup

    git clone https://github.com/BaeDoge/python-buyma-management.git
    cd python-buyma-management
    uv sync

Copy the example configuration files and fill in your own values:

    copy .env.example .env
    copy config.example.yaml config.yaml

Place the Google service-account credential file at secrets/service_account.json and configure the required BUYMA credentials locally. Never commit credentials, tokens, or populated configuration files.

## Run

Interactive price manager:

    uv run buyma_price_manager.py

Scheduled price manager:

    uv run buyma_price_scheduler.py

The scheduler runs on the local machine's clock and must remain running while scheduled tasks are expected to execute.

## Windows executable

Run the build script on Windows:

    build_exe.bat

The output executables are placed in dist/. See docs/USER_MANUAL.md for operational details and docs/BUILD_EXE.md for packaging information.

## Tests

    uv run pytest app/tests -q

The automated tests use mocked HTTP responses and Google Sheets objects. They do not update live BUYMA product prices. Live behaviour depends on account permissions, API availability, credentials, and the external service.

## Project layout

    buyma_price_manager.py       Interactive application entry point
    buyma_price_scheduler.py     Scheduled execution entry point
    config.example.yaml          Example application configuration
    app/                         Pricing, API, reporting, and scheduler modules
    app/tests/                   Automated tests
    docs/                        User and build documentation

## Security

Keep .env, config.yaml, and files under secrets/ out of version control. Use API credentials only in trusted environments and review the preview carefully before applying bulk changes.
