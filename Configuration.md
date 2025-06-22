RAI uses a YAML file to configure agents and teams. By default, it looks for a file named `raiagent.yaml` in `$HOME/.config/RAI/`. You can also specify a custom path using the `-cp` or `--config-path` flag.

## GUI Configuration (Recommended)

**Don't want to manually edit YAML files?** Use RAI's built-in GUI configuration tool:

```bash
rai --gui-config
```

This opens a graphical interface where you can easily:
- Create and configure agents
- Set up teams
- Configure tools
- Save configurations without writing YAML

**Note:** Configuration files created through the GUI are saved to `~/.config/RAI/raiconfig.yaml`.

## Manual YAML Configuration

If you prefer to manually edit YAML files, here's how to configure RAI:

## Agent Configuration

To define an agent, you need to add an entry to the `agents` list in your YAML file. Each agent has the following fields:

| Field | Type | Description | Required |
|---|---|---|---|
| `name` | string | Unique agent name. Must use only lowercase characters, numbers, `-`, or `_`. | Yes |
| `model` | string | The provider name (e.g., `openai`, `gemini`, `groq`). | Yes |
| `model-id`| string | The specific model ID to use (e.g., `gpt-4`, `gemini-2.0-pro`). | Yes |
| `apikey` | string | API key for the chosen provider. | Yes |
| `role` | string | A short sentence describing the agent's purpose. | Yes |
| `description`| string | A detailed description of the agent's capabilities. | Yes |
| `instructions`| string | A clear set of operational guidelines for the agent. | Yes |
| `tools` | list | A list of tools assigned to the agent. | No |
| `think` | boolean | Set to `true` to enable the agent to think and reason before responding. | No |

### Example Agent Configuration

```yaml
agents:
  - name: "web_pentest_agent"
    model: "gemini"
    model-id: "gemini-2.0-flash-exp"
    apikey: "YOUR_API_KEY"
    role: "An expert web application penetration tester."
    description: "This agent is an expert in web application penetration testing. It can identify and exploit vulnerabilities in web applications."
    instructions: "1. Scan the target for common vulnerabilities. 2. Attempt to exploit any identified vulnerabilities. 3. Report your findings in a clear and concise manner."
    think: true
```

## Team Configuration

To define a team, you need to add an entry to the `teams` list in your YAML file. Each team has the following fields:

| Field | Type | Description | Required |
|---|---|---|---|
| `name` | string | Unique team name. Must use only lowercase characters, numbers, `-`, or `_`. | Yes |
| `mode` | string | Team mode (e.g., `coordinate`, `route`, `collaborate`). | Yes |
| `model` | string | Provider name for internal logic. | Yes |
| `model-id`| string | Model ID used for internal processing. | Yes |
| `apikey` | string | API key for the team's model. | Yes |
| `instructions`| string | Instructions on how the team should collaborate. | Yes |
| `members` | list | A list of agent names that are part of the team. | Yes |
| `tools` | list | A list of tools assigned to the team. | No |
| `success_criteria` | string | The success criteria for the team's collaboration. | No |
| `think` | boolean | Set to `true` to enable team-wide reasoning before responding. | No |

### Example Team Configuration

```yaml
teams:
  - name: "pentest_team"
    mode: "collaborate"
    model: "gemini"
    model-id: "gemini-2.0-pro"
    apikey: "YOUR_API_KEY"
    instructions: "Collaborate to perform a comprehensive penetration test on the target."
    members:
      - "web_pentest_agent"
      - "network_scanner_agent"
    success_criteria: "A detailed report of all identified vulnerabilities."
```

## Tool Configuration

You can integrate external or internal tools with your agents and teams. RAI supports two types of tools: `sse` (Server-Sent Events) and `stdio` (standard I/O).

### SSE Tool

```yaml
- type: "sse"
  name: "tool_name"
  params:
    url: "http://host:port/endpoint"
    headers:
      Authorization: "Bearer your_token_here"
```

### Stdio Tool

```yaml
- type: "stdio"
  name: "tool_name"
  params:
    command: "command_to_run"
    args: ["arg1", "arg2"]
```