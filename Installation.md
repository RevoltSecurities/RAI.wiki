# Installation

This page provides instructions on how to install **RAI** on your system.

## Prerequisites

Before installing RAI, you need to have the following installed on your system:

*   **Python 3.12 or newer:** You can download the latest version of Python from the official [Python website](https://www.python.org/downloads/).
*   **uv:** RAI is installed using `uv`, a fast Python package manager. If you don't have `uv` installed, you can install it by following the instructions on the [official `uv` documentation](https://github.com/astral-sh/uv).

## Installation with `uv`

Once you have the prerequisites installed, you can install RAI using the following command:

```bash
uv tool install revolt-rai
```

This command will install the latest version of RAI and its dependencies in a dedicated virtual environment, so you don't have to worry about conflicts with other Python packages.

## Verifying the Installation

After the installation is complete, you can verify that RAI is installed correctly by running the following command:

```bash
rai --version
```

This should print the installed version of RAI.

You can also run the following command to see the help message:

```bash
rai -h
```

This will display all the available commands and options. 