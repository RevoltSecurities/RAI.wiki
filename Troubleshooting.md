This page provides detailed solutions for common issues you might encounter while using RAI.

## Common Error Messages

### "Config file not found"
**Error:** `Config file not found, please check the path exists.`

**Solution:**
1. Check if the configuration file exists at the expected location (`~/.config/RAI/raiagent.yaml`)
2. Create the directory if it doesn't exist:
   ```bash
   mkdir -p ~/.config/RAI
   ```
3. Use the GUI to create a configuration file:
   ```bash
   rai --gui-config
   ```
4. Or specify a custom path:
   ```bash
   rai -cp /path/to/your/config.yaml
   ```

### "API key authentication failed"
**Error:** Authentication errors with LLM providers

**Solution:**
1. Verify your API key is correct and not expired
2. Check if you have sufficient credits/balance
3. Ensure the provider name matches exactly (e.g., `openai`, `gemini`, `anthropic`)
4. Test your API key directly with the provider's API
5. Check if your API key has the necessary permissions

### "Model not found"
**Error:** Invalid model ID for the specified provider

**Solution:**
1. Verify the model ID is correct for your provider
2. Check the provider's documentation for available models
3. Ensure the model is available in your region/account
4. Try using a different model from the same provider

### "Permission denied"
**Error:** File permission issues

**Solution:**
1. Check file permissions on your configuration file:
   ```bash
   ls -la ~/.config/RAI/
   ```
2. Fix permissions if needed:
   ```bash
   chmod 644 ~/.config/RAI/raiagent.yaml
   ```
3. Ensure your user has write access to the configuration directory

## Installation Issues

### Python Version Issues
**Problem:** Installation fails due to Python version

**Solution:**
1. Check your Python version:
   ```bash
   python3 --version
   ```
2. Ensure you have Python 3.12 or newer
3. Update Python if necessary
4. Use a virtual environment if you have multiple Python versions

### uv Installation Issues
**Problem:** uv is not found or not working

**Solution:**
1. Install uv properly:
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
2. Restart your terminal
3. Verify uv is installed:
   ```bash
   uv --version
   ```

### Dependency Conflicts
**Problem:** Package conflicts during installation

**Solution:**
1. Use uv's isolated environment (it handles this automatically)
2. If issues persist, try:
   ```bash
   uv tool install revolt-rai --force
   ```
3. Check for conflicting Python packages in your system

## Configuration Issues

### YAML Syntax Errors
**Problem:** Invalid YAML syntax in configuration file

**Solution:**
1. Use a YAML validator to check syntax
2. Common issues to check:
   - Proper indentation (use spaces, not tabs)
   - Correct quote usage
   - Valid field names
3. Use the GUI configuration tool to avoid syntax errors:
   ```bash
   rai --gui-config
   ```

### Missing Required Fields
**Problem:** Configuration validation fails

**Solution:**
1. Ensure all required fields are present for agents:
   - `name`, `model`, `model-id`, `apikey`, `role`, `description`, `instructions`
2. Ensure all required fields are present for teams:
   - `name`, `mode`, `model`, `model-id`, `apikey`, `instructions`, `members`
3. Check the [Configuration](Configuration) page for field requirements

### Invalid Agent/Team Names
**Problem:** Names contain invalid characters

**Solution:**
1. Use only lowercase letters, numbers, hyphens (-), and underscores (_)
2. Avoid spaces and special characters
3. Ensure names are unique across agents and teams

## Runtime Issues

### Agent Not Responding
**Problem:** Agent is configured but not responding

**Solution:**
1. Check API key and model configuration
2. Verify network connectivity
3. Check if the agent's instructions are clear and complete
4. Try with verbose logging:
   ```bash
   rai --verbose
   ```
5. Test with a simple query first

### Team Collaboration Issues
**Problem:** Team members not working together properly

**Solution:**
1. Verify all team members are properly configured
2. Check the team's `mode` setting
3. Ensure `instructions` are clear about collaboration
4. Verify all member agents are accessible

### Tool Integration Problems
**Problem:** Custom tools not working

**Solution:**
1. For SSE tools:
   - Verify the URL is accessible
   - Check authentication headers
   - Test the endpoint directly
2. For stdio tools:
   - Ensure the command exists and is executable
   - Check command arguments
   - Verify the tool's output format

## GUI Issues

### GUI Won't Open
**Problem:** `rai --gui-config` fails to start

**Solution:**
1. Check if GUI dependencies are installed:
   ```bash
   pip install customtkinter pillow
   ```
2. Ensure your system supports GUI applications
3. Try running with verbose logging:
   ```bash
   rai --gui-config --verbose
   ```
4. Check for display/display server issues on Linux

### GUI Configuration Not Saving
**Problem:** Changes in GUI are not persisted

**Solution:**
1. Check write permissions to `~/.config/RAI/`
2. Verify the save location: `~/.config/RAI/raiconfig.yaml`
3. Try saving with a different filename
4. Check disk space

## Web Interface Issues

### Web API Won't Start
**Problem:** `rai --web-api` fails

**Solution:**
1. Check if port is available:
   ```bash
   netstat -tulpn | grep :8000
   ```
2. Try a different port:
   ```bash
   rai --web-api --port 8080
   ```
3. Ensure you have agents configured
4. Check firewall settings

### Web Interface Not Accessible
**Problem:** Can't access the web interface

**Solution:**
1. Check the host binding (default: 127.0.0.1)
2. Try binding to all interfaces:
   ```bash
   rai --web-api --host 0.0.0.0
   ```
3. Check firewall rules
4. Verify the URL in your browser

## Performance Issues

### Slow Response Times
**Problem:** Agents are responding slowly

**Solution:**
1. Check your internet connection
2. Try a faster provider (e.g., Groq for speed)
3. Use smaller/faster models
4. Check if the provider is experiencing issues
5. Monitor your API rate limits

### High API Costs
**Problem:** Unexpected high costs

**Solution:**
1. Monitor your usage with provider dashboards
2. Use local models for development (Ollama, LMStudio)
3. Choose cost-effective providers
4. Optimize your prompts to reduce token usage
5. Set up usage alerts with your provider

## Debugging Tips

### Enable Verbose Logging
Use the `--verbose` flag to get detailed output:
```bash
rai --verbose
```

### Check Configuration
Validate your configuration file:
```bash
rai -cp /path/to/config.yaml --verbose
```

### Test Individual Components
1. Test API keys directly with providers
2. Verify model availability
3. Check tool endpoints independently
4. Test network connectivity

### Common Debug Commands
```bash
# Check RAI version
rai --version

# Show help
rai -h

# Check for updates
rai -sup

# Update RAI
rai -up
```

## Getting Help

If you're still experiencing issues:

1. **Check the logs:** Use `--verbose` flag for detailed output
2. **Search existing issues:** Check the [GitHub issues](https://github.com/RevoltSecurities/RAI/issues)
3. **Create a new issue:** Include:
   - RAI version (`rai --version`)
   - Error messages
   - Configuration (with sensitive data removed)
   - Steps to reproduce
   - System information

4. **Check the FAQ:** See [FAQ](FAQ) for common questions
5. **Review documentation:** Ensure you're following the correct procedures 