This page contains answers to commonly asked questions about RAI.

## General Questions

### What is RAI?
RAI (Revolt AI Agent) is a modern, YAML-driven CLI tool and framework for building intelligent agents and agent teams tailored for cybersecurity automation, offensive security, and penetration testing operations.

### What makes RAI different from other AI agent frameworks?
RAI is specifically designed for cybersecurity professionals with features like:
- YAML-based configuration (no coding required)
- Built-in support for multiple LLM providers
- Team collaboration capabilities
- Tool integration via SSE and stdio
- Cybersecurity-first design principles

### Is RAI free to use?
Yes, RAI is open-source and free to use. However, you'll need to pay for API usage with the LLM providers you choose to use.

## Installation & Setup

### What are the system requirements?
- Python 3.12 or newer
- uv package manager
- Internet connection for API access

### How do I install RAI?
```bash
uv tool install revolt-rai
```

### I'm getting an error during installation. What should I do?
1. Ensure you have Python 3.12+ installed
2. Make sure uv is properly installed
3. Check your internet connection
4. Try running `uv tool install revolt-rai --force` to force reinstall

### Where is the configuration file located?
By default, RAI looks for `raiagent.yaml` in `~/.config/RAI/`. You can specify a custom path using the `-cp` flag.

## Configuration

### Do I need to manually edit YAML files?
No! You can use the GUI configuration tool by running:
```bash
rai --gui-config
```
This will open a graphical interface where you can easily configure agents and teams without editing YAML files manually.

### Where are GUI-generated config files saved?
Configuration files created through the GUI are saved to `~/.config/RAI/raiconfig.yaml`.

### How do I add a new agent?
You can either:
1. Use the GUI: `rai --gui-config`
2. Manually edit the YAML file and add an entry under the `agents` section

### What's the difference between agents and teams?
- **Agents** are individual AI entities with specific roles and capabilities
- **Teams** are groups of agents that work together collaboratively

### How do I get API keys for LLM providers?
Visit the provider's official website:
- OpenAI: [platform.openai.com](https://platform.openai.com)
- Anthropic: [console.anthropic.com](https://console.anthropic.com)
- Google: [makersuite.google.com](https://makersuite.google.com)
- And others as listed in [Supported LLMs](Supported-LLMs)

## Usage

### How do I start using RAI?
Simply run:
```bash
rai
```
This will start the interactive shell with your configured agents and teams.

### How do I switch between agents or teams?
In the interactive shell, you can use commands to switch between different agents or teams. The exact commands depend on your configuration.

### Can I use RAI without an internet connection?
You can use local models like Ollama or LMStudio, but you'll need internet for initial setup and updates.

### How do I update RAI?
```bash
rai -up
```

### What's the web interface for?
The web interface (`rai --web-api`) provides a graphical playground for interacting with your agents and teams, useful for those who prefer a web-based interface over the CLI.

## Troubleshooting

### My agent isn't responding properly
1. Check your API key is correct
2. Verify the model ID is valid for your provider
3. Ensure you have sufficient API credits
4. Check the agent's instructions and role configuration

### I'm getting authentication errors
- Verify your API key is correct and not expired
- Check if your API key has the necessary permissions
- Ensure you're using the correct provider name in the configuration

### The configuration file isn't being read
1. Check the file path is correct
2. Verify the YAML syntax is valid
3. Ensure the file has proper permissions
4. Try using the `-cp` flag to specify the exact path

### GUI isn't opening
1. Ensure you have the required GUI dependencies installed
2. Check if your system supports the GUI framework
3. Try running with verbose logging: `rai --gui-config --verbose`

### Web interface won't start
1. Check if the specified port is available
2. Ensure you have agents configured
3. Try a different port: `rai --web-api --port 8080`

## Advanced Usage

### Can I create custom tools?
Yes, RAI supports custom tools via:
- **SSE (Server-Sent Events):** For web-based tools
- **stdio:** For local command-line tools

### How do I enable agent reasoning?
Add `think: true` to your agent or team configuration to enable reasoning before responses.

### Can agents communicate with each other?
Yes, agents in teams can communicate and collaborate with each other based on the team's configuration.

### How do I optimize for cost?
- Use local models (Ollama, LMStudio) for development
- Choose cost-effective providers for production
- Monitor your API usage
- Use appropriate model sizes for your tasks

### Can I use RAI in production environments?
Yes, RAI is designed for production use, but ensure you:
- Secure your API keys
- Monitor usage and costs
- Test thoroughly before deployment
- Follow security best practices

## Support

### Where can I get help?
- Check this wiki for documentation
- Visit the [GitHub repository](https://github.com/RevoltSecurities/RAI)
- Open an issue on GitHub for bugs
- Check the README for additional resources

### How do I report a bug?
Please open an issue on the [GitHub repository](https://github.com/RevoltSecurities/RAI/issues) with:
- A clear description of the problem
- Steps to reproduce
- Your configuration (with sensitive data removed)
- Error messages and logs 