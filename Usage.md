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

---

### Example: Running RAI Web Playground and Connecting Agno UI

To start the RAI web interface with a custom config and specific host/port, run:

```bash
rai -web -host 127.0.0.1 -p 8080 -cp ~/.config/RAI/raiconfig.yaml
```

After running this command, you should see output similar to:

```
[11:58:55]  [INFO]: Starting RAI web interface, please wait!
╭───────────────────────────────────────────────────────────────── RAI Web Playground ──────────────────────────────────────────────────────────────────╮
│                                                                                                                                                       │
│                          🌐 RAI Web Interface Started Successfully                                                                                    │
│                                                                                                                                                       │
│                          Instructions:                                                                                                                │
│                          • Use Agno Agent UI to interact with your agents and Teams in a web playground if you have privacy concern about your chats  │
│                          • Ensure your agents are listening on the correct ports.                                                                     │
│                                                                                                                                                       │
│                          API Endpoint: http://127.0.0.1:8080/v1                                                                                       │
│                          Agno UI Link: https://app.agno.com/playground/agents?endpoint=127.0.0.1:8080/v1                                              │
│                          API Doc Link: http://127.0.0.1:8080/docs                                                                                     │
│                                                                                                                                                       │
│                          ⚡ Tip: Use RAI GUI mode to generate new agents and teams and  memory configurations                                         │
│                                                                                                                                                       │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
INFO:     Started server process [435036]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8080 (Press CTRL+C to quit)
```

#### Connecting Agno UI to RAI API

1. Open the Agno UI link provided in the output (e.g., [https://app.agno.com/playground/agents?endpoint=127.0.0.1:8080/v1](https://app.agno.com/playground/agents?endpoint=127.0.0.1:8080/v1)).
2. Log in to your Agno account.
3. In the right sidebar, find the **ENDPOINT** section and click to add a new endpoint.
4. When prompted, enter:
   - **ENDPOINT URL**: `http://127.0.0.1:8080/v1`
   - **Name**: (Any name you like, e.g., `Local RAI API`)

![Add Endpoint](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/add_endpoint.png)

5. Save the endpoint. You can now interact with your RAI agents via the Agno web UI.

---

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