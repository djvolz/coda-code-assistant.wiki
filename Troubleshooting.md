# Troubleshooting Guide

This guide helps you resolve common issues when installing and using Coda.

## Installation Issues

### Network/DNS Resolution Errors

If you encounter errors like:
- `dns error: failed to lookup address information`
- `client error (Connect)`
- Failed package downloads

**Common causes and solutions:**

#### 1. VPN Interference
- Disable VPN and try again
- Some VPNs interfere with package downloads

#### 2. Proxy Environment Variables
Check for lingering proxy settings:
```bash
env | grep -i proxy
```

Clear them if not needed:
```bash
unset HTTP_PROXY HTTPS_PROXY NO_PROXY
```
Reset your terminal session after clearing.

#### 3. Corporate Network
If behind a corporate firewall, configure proxy:
```bash
export HTTP_PROXY=http://your-proxy:port
export HTTPS_PROXY=http://your-proxy:port
```

#### 4. DNS Cache Issues
- **macOS**: `sudo dscacheutil -flushcache`
- **Linux**: `sudo systemctl restart systemd-resolved`
- **Windows**: `ipconfig /flushdns`

#### 5. Package Manager Cache
Clear uv cache and reinstall:
```bash
uv cache clean
rm -rf .venv && uv sync
```

### Python Version Issues

**Error**: `ImportError` or compatibility issues

**Solution**: Ensure you have Python 3.11 or higher:
```bash
python --version
# Should show 3.11.x or higher
```

If using multiple Python versions, explicitly use the correct one:
```bash
python3.11 -m pip install uv
uv sync
```

### Permission Errors

**Error**: Permission denied during installation

**Solution**:
```bash
# Don't use sudo with uv
# Instead, ensure proper user permissions
chmod -R 755 ~/.local/share/
```

## Runtime Issues

### OCI Provider Issues

#### Missing Compartment ID
```
ValueError: compartment_id is required
```

**Solution**: Set compartment ID via one of:

**Environment variable**:
```bash
export OCI_COMPARTMENT_ID="ocid1.compartment.oc1..xxxxxxxx"
```

**Config file** (`~/.config/coda/config.toml`):
```toml
[providers.oci_genai]
compartment_id = "ocid1.compartment.oc1..xxxxxxxx"
```

#### OCI Config Not Found
```
ConfigFileNotFound: OCI config file not found
```

**Solution**:
1. Ensure `~/.oci/config` exists
2. Run `oci setup config` to create it
3. Verify OCI CLI installation: `oci --version`

#### Authentication Errors
```
ServiceError: Authentication failed
```

**Solution**:
1. Check OCI config file format
2. Verify key file exists and has correct permissions:
   ```bash
   chmod 600 ~/.oci/private_key.pem
   ```
3. Test OCI CLI: `oci iam region list`

#### No Models Available
```
Error: No models available for provider oci-genai
```

**Solution**:
1. Verify compartment has access to GenAI service
2. Check region configuration
3. Ensure models are enabled in your tenancy

### Provider Connection Issues

#### Connection Timeouts
```
httpx.ConnectTimeout: timed out
```

**Solution**:
1. Check internet connection
2. Verify provider endpoints are accessible
3. Try different models or providers
4. Enable debug mode: `uv run coda --debug`

#### API Key Issues
```
AuthenticationError: Invalid API key
```

**Solution** (for OpenAI, Anthropic, etc.):
1. Verify API key is correct
2. Check environment variable name:
   ```bash
   echo $OPENAI_API_KEY
   echo $ANTHROPIC_API_KEY
   ```
3. Ensure no extra spaces or characters

### CLI Issues

#### Command Not Found
```
bash: coda: command not found
```

**Solution**:
```bash
# Use uv run instead
uv run coda

# Or activate virtual environment
source .venv/bin/activate
coda
```

#### Streaming Issues
**Problem**: Text appears in chunks or seems frozen

**Solution**:
1. Try different models
2. Check network stability
3. Enable debug mode to see detailed logs
4. Restart Coda

#### Terminal Display Issues
**Problem**: Broken text formatting or colors

**Solution**:
1. Check terminal compatibility
2. Try different themes: `/theme`
3. Update terminal emulator
4. Set environment: `export TERM=xterm-256color`

## Configuration Issues

### Config File Problems
**Error**: Config file not loading

**Solution**:
1. Check file location: `~/.config/coda/config.toml`
2. Verify TOML syntax: `python -c "import tomlkit; tomlkit.load(open('~/.config/coda/config.toml'))"`
3. Check file permissions: `chmod 644 ~/.config/coda/config.toml`

### Theme Issues
**Problem**: Theme not loading or broken display

**Solution**:
1. Reset to default: `/theme default`
2. List available themes: `/theme list`
3. Check terminal color support
4. Try a different theme variant (e.g., `monokai_dark` vs `monokai_light`)
5. Ensure terminal supports 256 colors: `echo $TERM`

## Tool & Agent Issues

### Tools Not Working
**Problem**: AI can't use tools or tools fail

**Solution**:
1. Check agent mode is enabled: `/agent status`
2. Enable agent mode: `/agent on`
3. Verify provider supports tools: Some models don't support function calling
4. Check specific tool status: `/tools status`
5. Enable debug mode to see tool calls: `uv run coda --debug`

### Permission Denied for Tools
**Problem**: Tools fail with permission errors

**Solution**:
1. Check file permissions in working directory
2. Verify tool is enabled: `/tools info <tool_name>`
3. Enable confirmation mode for safety:
   ```toml
   [tools]
   require_confirmation = true
   ```

### Tool Execution Errors
**Problem**: Tools execute but return errors

**Solution**:
1. Check working directory is correct
2. Verify required files/programs exist
3. Review tool output in debug mode
4. Disable problematic tools: `/tools disable <tool_name>`

## Performance Issues

### Slow Responses
**Problem**: AI responses take too long

**Solution**:
1. Try smaller/faster models
2. Check network latency
3. Switch providers temporarily
4. Use one-shot mode for simple queries: `uv run coda --one-shot "question"`
5. Disable unnecessary tools to reduce processing

### High Resource Usage
**Problem**: Coda using too much CPU/memory

**Solution**:
1. Close unused sessions: `/session delete old-sessions`
2. Restart Coda periodically
3. Check for memory leaks in debug mode
4. Reduce agent max_iterations in config:
   ```toml
   [agent]
   max_iterations = 5  # Lower from default 10
   ```

## Debugging

### Enable Debug Mode
Get detailed logging:
```bash
uv run coda --debug
```

### Check Version Information
```bash
uv run coda --version
```

### Verify Installation
```bash
# Test basic functionality
uv run coda --one-shot "Hello"

# List available models
uv run coda --list-models

# Check provider status
uv run coda --provider ollama --list-models
```

### Log Files
Check logs in:
- `~/.local/share/coda/logs/`
- Use debug mode for real-time output

## Getting Help

If issues persist:

1. **Check existing issues**: [GitHub Issues](https://github.com/djvolz/coda-code-assistant/issues)

2. **Search the wiki**: Use the search function above

3. **Create a new issue** with:
   - Complete error message
   - System information (OS, Python version)
   - Steps to reproduce
   - Debug output (use `--debug` flag)

4. **Join discussions**: [GitHub Discussions](https://github.com/djvolz/coda-code-assistant/discussions)

### Issue Template

When reporting issues, please include:

```
**Environment:**
- OS: [e.g., macOS 14.0, Ubuntu 22.04]
- Python version: [output of `python --version`]
- Coda version: [output of `uv run coda --version`]

**Problem:**
[Describe what you expected vs what happened]

**Error message:**
```
[Paste full error message here]
```

**Steps to reproduce:**
1. [First step]
2. [Second step]
3. [And so on...]

**Debug output:**
```
[Output from `uv run coda --debug`]
```
```

---

*See also: [[Configuration]], [[Getting Started]], [[Development Guide]]*