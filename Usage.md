This page explains how to use the **RAI** command-line interface (CLI).

## Basic Usage

The basic syntax for using RAI is:

```bash
rai [flags]
```

## Flags

RAI supports the following command-line flags:

| Flag | Long Flag | Description |
|---|---|---|
| `-h` | `--help` | Show the help message and exit. |
| `-v` | `--version` | Show the current version of RAI. |
| `-cp`| `--config-path` | Path to your YAML config file (default: `$HOME/.config/RAI/raiagent.yaml`). |
| `-sup`| `--show-updates` | Show the latest update details. |
| `-up`| `--update` | Update RAI to the latest version. |
| `--gui-config` | | Launch the GUI for configuration. |
| `--web-api` | | Start the web API and playground. |
| `--host` | | The host to bind the web API to (default: `127.0.0.1`). |
| `--port` | | The port to bind the web API to (default: `8000`). |
| `--verbose` | | Enable verbose logging. |

## Interactive Shell

To start the interactive shell, simply run `rai` without any flags:

```bash
rai
```

This will load the agents and teams from your configuration file and drop you into an interactive shell where you can communicate with them.

## Using a Custom Configuration File

To use a custom configuration file, use the `-cp` or `--config-path` flag:

```bash
rai -cp /path/to/your/config.yaml
```

## Starting the Web UI

To start the web-based playground, use the `--web-api` flag:

```bash
rai --web-api
```

You can also specify the host and port using the `--host` and `--port` flags:

```bash
rai --web-api --host 0.0.0.0 --port 8080
```

## Updating RAI

To update RAI to the latest version, run the following command:

```bash
rai -up
```

## CLI Interface Example

Here's what the RAI interactive shell looks like in action:

![RAI GUI Configuration](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/rai_web_ui_logs.png)
*RAI logs showing detailed application activity and debugging information*

![RAI Advanced Features](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/web_playground.png)
*RAI web interface based on Agno framework, web UI chatbot for interactive agent communication* 