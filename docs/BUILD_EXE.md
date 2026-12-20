# Windows Build Overview

This document describes the public build workflow for the Windows application package. It does not include account setup, authentication, credentials, or live-service operating procedures.

## Build Environment

- Windows
- Python 3.11
- uv
- The dependencies declared in `pyproject.toml`

Install the project dependencies:

```powershell
uv sync
```

Run the project's automated tests before packaging:

```powershell
uv run pytest app/tests -q
```

## Build

The repository includes a Windows build script for packaging the application. Run the script from the project root in a trusted development environment:

```powershell
.\build_exe.bat
```

The generated application package is written to the build output directory.

## Configuration and Sensitive Data

The public repository contains only example configuration. Account-specific settings, authentication material, populated configuration files, and private operational data must be supplied separately in an approved environment. They must not be embedded in an executable distributed publicly or committed to source control.

## Validation

After packaging, verify that:

- The executable starts in the intended Windows environment.
- Required non-sensitive application settings are loaded correctly.
- Preview and validation steps work before any external change is attempted.
- The automated tests continue to pass.

This guide intentionally avoids documenting private account and authentication procedures.
