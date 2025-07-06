This page contains screenshots of the **RAI** application in action, showcasing both the CLI interface and the GUI configuration tool.

## RAI Demo

This screenshot shows the interactive shell of RAI, where a user is interacting with an agent.

![RAI Demo](https://private-user-images.githubusercontent.com/119435129/439670118-c2926693-6b54-4a68-8ba1-cc7fde6fb479.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTA1ODI0ODYsIm5iZiI6MTc1MDU4MjE4NiwicGF0aCI6Ii8xMTk0MzUxMjkvNDM5NjcwMTE4LWMyOTI2NjkzLTZiNTQtNGE2OC04YmExLWNjN2ZkZTZmYjQ3OS5naWY_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwNjIyJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDYyMlQwODQ5NDZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03MmJmMGM0ZTRiNGQ5NTZmYjIwYmUxM2EyNThiOWFkZTBiMmFiNTQxMGJlN2EzMmUxZTZmNzkyNzJkMWQ1NTE1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.fdosxow59NI4wmoAT3bqRZHNFnZBsx4OL50zUWjvUb4)

## GUI Configuration Tool

RAI includes a powerful GUI configuration tool that allows you to create and manage agents and teams without manually editing YAML files. Access it by running `rai --gui-config`.

### Configuration Builder

The main configuration builder interface where you can manage all your agents and teams.

![Configuration Builder](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/config_builder.png)

### Adding an Agent

The interface for creating and configuring a new AI agent with all its properties.

![Add Agent](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/add_agent.png)

### Adding a Team

The interface for creating and configuring a new team of agents with collaboration settings.

![Add Team](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/add_team.png)

### Adding Memory Configuration

The interface for configuring memory settings for agents and teams.

![Add Memory](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/add_memory.png)

### Saving Configuration

The save dialog showing where configuration files are stored and how to manage them.

![Save Configuration](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/save_config.png)

## Features Highlighted

### GUI Configuration Benefits
- **No YAML Editing Required**: Create complex configurations through an intuitive interface
- **Visual Agent Management**: See all your agents and teams at a glance
- **Easy Configuration**: Fill out forms instead of writing YAML syntax
- **Validation**: Built-in validation prevents configuration errors
- **File Management**: Easy save and load functionality

### Configuration File Location
When using the GUI, configuration files are automatically saved to `~/.config/RAI/raiconfig.yaml` for easy access and management.

## Getting Started with GUI

1. **Launch the GUI:**
   ```bash
   rai --gui-config
   ```

2. **Create your first agent** using the "Add Agent" interface
3. **Set up teams** using the "Add Team" interface
4. **Configure memory** if needed for your use case
5. **Save your configuration** and start using RAI

The GUI makes it easy to get started with RAI without needing to understand YAML syntax or manually edit configuration files.

## Additional Screenshots

### RAI Interface Screenshots

Here are some additional screenshots showing RAI in action:

![RAI Screenshot 1](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/rai_help_menu.png)
*RAI interface showing the main application window*

![RAI Screenshot 2](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/rai_config.png)
*RAI interface demonstrating agent interaction*

![RAI Screenshot 3](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/rai_web_ui_logs.png)
*RAI logs showing detailed application activity and debugging information*

![RAI Screenshot 4](https://raw.githubusercontent.com/RevoltSecurities/RAI/refs/heads/v1.0.1/static/web_playground.png)
*RAI web interface based on Agno framework, web UI chatbot for interactive agent communication* 