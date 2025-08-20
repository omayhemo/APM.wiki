# APM Environment Variables Configuration Guide

This guide provides comprehensive documentation for all environment variables used in the Coherence APM Framework v4.2.0.

## Environment Variable Overview

Coherence APM supports environment variables through:

1. **System Environment Variables**: Set in your shell or system configuration
2. **TTS Configuration**: Variables controlling text-to-speech behavior
3. **Voice Notifications**: Variables controlling audio feedback
4. **Debug Settings**: Variables for troubleshooting and development

## Core TTS Variables

### TTS_PROVIDER
**Description**: Text-to-speech provider selection  
**Values**: `system`, `piper`, `elevenlabs`, `discord`, `none`  
**Default**: `system`  
**Usage**: Determines which TTS provider voice scripts use  

```bash
# Use system default TTS (macOS say, Linux espeak)
export TTS_PROVIDER="system"

# Use Piper neural TTS
export TTS_PROVIDER="piper"

# Use ElevenLabs cloud TTS
export TTS_PROVIDER="elevenlabs"

# Disable TTS
export TTS_PROVIDER="none"
```

### TTS_VOICE_SPEED
**Description**: Speech rate control  
**Values**: `0.5` to `2.0` (decimal)  
**Default**: `1.0`  
**Usage**: Controls speaking speed for voice notifications  

```bash
# Slower speech
export TTS_VOICE_SPEED="0.8"

# Faster speech
export TTS_VOICE_SPEED="1.5"
```

### TTS_VOICE_VOLUME
**Description**: Audio volume level  
**Values**: `0.0` to `1.0` (decimal)  
**Default**: `0.8`  
**Usage**: Controls volume of voice notifications  

```bash
# Quieter notifications
export TTS_VOICE_VOLUME="0.5"

# Louder notifications
export TTS_VOICE_VOLUME="1.0"
```

## Voice Control Variables

### VOICE_NOTIFICATIONS_ENABLED
**Description**: Global toggle for voice notification system  
**Values**: `true`, `false`  
**Default**: `true`  
**Usage**: Enables/disables all voice feedback from APM personas  

```bash
# Enable voice notifications
export VOICE_NOTIFICATIONS_ENABLED="true"

# Disable for quiet operation
export VOICE_NOTIFICATIONS_ENABLED="false"
```

### APM_DEBUG
**Description**: Enable debug mode for troubleshooting  
**Values**: `true`, `false`  
**Default**: `false`  
**Usage**: Controls debug output from APM components  

```bash
# Enable debug mode
export APM_DEBUG="true"

# Disable debug mode
export APM_DEBUG="false"
```

## ElevenLabs TTS Variables (Optional)

### ELEVENLABS_API_KEY
**Description**: API key for ElevenLabs TTS service  
**Values**: Your ElevenLabs API key  
**Default**: None (required for ElevenLabs provider)  
**Usage**: Enables ElevenLabs cloud TTS functionality  

```bash
export ELEVENLABS_API_KEY="your_api_key_here"
export TTS_PROVIDER="elevenlabs"
```

### ELEVENLABS_VOICE_ID
**Description**: Voice ID for ElevenLabs TTS  
**Values**: ElevenLabs voice ID  
**Default**: Default voice  
**Usage**: Selects specific voice for ElevenLabs TTS  

```bash
export ELEVENLABS_VOICE_ID="voice_id_here"
```

## Piper TTS Variables (Optional)

### PIPER_VOICE_MODEL
**Description**: Piper voice model selection  
**Values**: Piper voice model name  
**Default**: Default Piper voice  
**Usage**: Selects voice model for Piper TTS  

```bash
export PIPER_VOICE_MODEL="en_US-lessac-medium"
export TTS_PROVIDER="piper"
```

### PIPER_MODEL_PATH
**Description**: Path to Piper voice models  
**Values**: Directory path  
**Default**: System default  
**Usage**: Specifies location of Piper voice models  

```bash
export PIPER_MODEL_PATH="/path/to/piper/models"
```

## Development Integration Variables

### MCP_PLOPDOCK_ENABLED
**Description**: Enable MCP Plopdock integration  
**Values**: `true`, `false`  
**Default**: `true`  
**Usage**: Enables development server management through MCP Plopdock  

```bash
export MCP_PLOPDOCK_ENABLED="true"
```

### MCP_DEBUG_PORT
**Description**: Port for MCP Plopdock dashboard  
**Values**: Port number (1024-65535)  
**Default**: `8080`  
**Usage**: Configures dashboard access port  

```bash
export MCP_DEBUG_PORT="3001"
```

### AUTO_DETECT_SERVERS
**Description**: Automatically detect development servers  
**Values**: `true`, `false`  
**Default**: `true`  
**Usage**: Enables automatic server detection and management  

```bash
export AUTO_DETECT_SERVERS="true"
```


## Discord TTS Variables (Optional)

### DISCORD_BOT_TOKEN
**Description**: Discord bot token for TTS integration  
**Values**: Your Discord bot token  
**Default**: None (required for Discord provider)  
**Usage**: Enables Discord TTS functionality  

```bash
export DISCORD_BOT_TOKEN="your_bot_token_here"
export TTS_PROVIDER="discord"
```

### DISCORD_CHANNEL_ID  
**Description**: Discord channel ID for TTS output  
**Values**: Discord channel ID  
**Default**: None  
**Usage**: Specifies channel for Discord TTS messages  

```bash
export DISCORD_CHANNEL_ID="your_channel_id_here"
```

## Quick Setup Examples

### Basic Configuration
```bash
# Enable voice notifications with system TTS
export VOICE_NOTIFICATIONS_ENABLED="true"
export TTS_PROVIDER="system"
export TTS_VOICE_SPEED="1.0"
export TTS_VOICE_VOLUME="0.8"
```

### Silent Operation
```bash
# Disable all voice notifications
export VOICE_NOTIFICATIONS_ENABLED="false"
export TTS_PROVIDER="none"
```

### ElevenLabs Setup
```bash
# Use ElevenLabs cloud TTS
export VOICE_NOTIFICATIONS_ENABLED="true"
export TTS_PROVIDER="elevenlabs"
export ELEVENLABS_API_KEY="your_api_key_here"
export TTS_VOICE_SPEED="1.0"
```

### Development Mode
```bash
# Enable debug output
export APM_DEBUG="true"
export VOICE_NOTIFICATIONS_ENABLED="true"
export TTS_PROVIDER="system"
```

## Environment Configuration Files

### Shell Configuration
Add to `~/.bashrc` or `~/.zshrc`:
```bash
# Coherence APM Configuration
export VOICE_NOTIFICATIONS_ENABLED="true"
export TTS_PROVIDER="system"
export TTS_VOICE_SPEED="1.0"
```

### Project-Specific Configuration
Create `.env` file in project root:
```bash
# Project-specific APM settings
TTS_PROVIDER=system
TTS_VOICE_SPEED=1.2
VOICE_NOTIFICATIONS_ENABLED=true
```

## Environment Variable Configuration Methods

### Method 1: System Environment

Set in your shell profile (`.bashrc`, `.zshrc`, etc.):

```bash
# Add to ~/.bashrc or ~/.zshrc
export APM_ROOT="/path/to/.apm"
export VOICE_NOTIFICATIONS_ENABLED="true"
export DEBUG_LOGGING_ENABLED="false"
```

### Method 2: .env File

Create `{{APM_ROOT}}/.env`:

```bash
# APM Framework Configuration
APM_ENVIRONMENT=development
VOICE_NOTIFICATIONS_ENABLED=true
PARALLEL_EXECUTION_ENABLED=true
DEBUG_LOGGING_ENABLED=false

# Voice Configuration
VOICE_ENGINE=system
VOICE_SPEED=1.2
VOICE_VOLUME=0.8

# Session Management
AUTO_ARCHIVE_ENABLED=true
SESSION_BACKUP_ENABLED=true
MAX_SESSION_HISTORY=50

# Development Integration
MCP_PLOPDOCK_ENABLED=true
MCP_DEBUG_PORT=8080
```

### Method 3: Settings.json Integration

Reference environment variables in `{{APM_ROOT}}/settings.json`:

```json
{
  "apm": {
    "root_path": "${APM_ROOT}",
    "environment": "${APM_ENVIRONMENT:-development}"
  },
  "voice_notifications": {
    "enabled": "${VOICE_NOTIFICATIONS_ENABLED:-true}",
    "engine": "${VOICE_ENGINE:-system}",
    "speed": "${VOICE_SPEED:-1.0}"
  }
}
```

### Method 4: Docker Environment

For containerized deployments:

```dockerfile
# Dockerfile
ENV APM_ROOT=/app/.apm
ENV VOICE_NOTIFICATIONS_ENABLED=false
ENV PARALLEL_EXECUTION_ENABLED=true
ENV APM_ENVIRONMENT=production
```

## Environment-Specific Configurations

### Development Environment

```bash
# Development optimized settings
export APM_ENVIRONMENT="development"
export DEBUG_LOGGING_ENABLED="true"
export VOICE_NOTIFICATIONS_ENABLED="true"
export MCP_PLOPDOCK_ENABLED="true"
export SESSION_BACKUP_ENABLED="true"
export ENABLE_PERFORMANCE_MONITORING="true"
```

### Production Environment

```bash
# Production optimized settings
export APM_ENVIRONMENT="production"
export DEBUG_LOGGING_ENABLED="false"
export VOICE_NOTIFICATIONS_ENABLED="false"
export MCP_PLOPDOCK_ENABLED="false"
export SESSION_BACKUP_ENABLED="false"
export ENABLE_PERFORMANCE_MONITORING="false"
export APM_SECURITY_MODE="strict"
```

### Team Environment

```bash
# Team collaboration settings
export APM_ENVIRONMENT="staging"
export VOICE_NOTIFICATIONS_ENABLED="false"
export SESSION_BACKUP_ENABLED="true"
export MAX_SESSION_HISTORY="200"
export AUTO_ARCHIVE_ENABLED="true"
```

## Environment Variable Validation

### Validation Script

Create `{{APM_ROOT}}/scripts/validate-env.sh`:

```bash
#!/bin/bash
# APM Environment Variable Validation Script

echo "=== APM Environment Variable Validation ==="

# Required variables
required_vars=("APM_ROOT" "PROJECT_ROOT" "INSTALLER_ROOT")

for var in "${required_vars[@]}"; do
    if [[ -z "${!var}" ]]; then
        echo "❌ ERROR: Required variable $var is not set"
        exit 1
    else
        echo "✅ $var: ${!var}"
    fi
done

# Optional variables with defaults
echo -e "\n=== Optional Variables ==="
echo "APM_ENVIRONMENT: ${APM_ENVIRONMENT:-development}"
echo "VOICE_NOTIFICATIONS_ENABLED: ${VOICE_NOTIFICATIONS_ENABLED:-true}"
echo "PARALLEL_EXECUTION_ENABLED: ${PARALLEL_EXECUTION_ENABLED:-true}"
echo "DEBUG_LOGGING_ENABLED: ${DEBUG_LOGGING_ENABLED:-false}"

echo -e "\n✅ Environment validation complete"
```

### Runtime Validation

APM performs runtime validation of critical environment variables:

- **Path Variables**: Validates that paths exist and are accessible
- **Boolean Variables**: Ensures boolean values are valid (`true`/`false`)
- **Numeric Variables**: Validates ranges and formats
- **Enum Variables**: Checks against allowed values

## Troubleshooting Environment Variables

### Common Issues

#### Issue: Variable not recognized
**Symptoms**: APM uses default values instead of set environment variables
**Solutions**:
- Verify variable is exported: `export VARIABLE_NAME="value"`
- Check spelling and case sensitivity
- Restart shell session or source profile
- Verify .env file is in correct location

#### Issue: Path variables pointing to wrong locations
**Symptoms**: APM can't find files or directories
**Solutions**:
- Use absolute paths, not relative paths
- Verify paths exist: `ls -la $APM_ROOT`
- Check permissions: `ls -la $(dirname $APM_ROOT)`
- Re-run installation script if paths are incorrect

#### Issue: Voice notifications not working
**Symptoms**: No audio output from personas
**Solutions**:
- Check `VOICE_NOTIFICATIONS_ENABLED="true"`
- Verify `VOICE_ENGINE` is supported on your system
- Test TTS: `say "test"` or `espeak "test"`
- Check audio permissions and system volume

#### Issue: Performance issues
**Symptoms**: Slow APM operations
**Solutions**:
- Increase `MAX_CONCURRENT_AGENTS` for better parallel performance
- Disable `DEBUG_LOGGING_ENABLED` in production
- Enable `CACHE_ENABLED` for repeated operations
- Monitor `MEMORY_LIMIT_MB` usage

## Environment Variable Migration

### v3.x to v4.0 Migration

```bash
# Deprecated variables (remove these)
unset TASK_TOOL_ENABLED  # Now always false (native sub-agents only)
unset LEGACY_PARALLEL_MODE  # Removed in v4.0

# New variables in v4.0
export PARALLEL_EXECUTION_ENABLED="true"
export MAX_CONCURRENT_AGENTS="4"
export COORDINATION_TIMEOUT_SECONDS="300"
```

### Migration Script

```bash
#!/bin/bash
# Migrate environment variables to v4.0

echo "Migrating APM environment variables to v4.0..."

# Remove deprecated variables
unset TASK_TOOL_ENABLED
unset LEGACY_PARALLEL_MODE

# Set new default values
export PARALLEL_EXECUTION_ENABLED="${PARALLEL_EXECUTION_ENABLED:-true}"
export MAX_CONCURRENT_AGENTS="${MAX_CONCURRENT_AGENTS:-4}"
export COORDINATION_TIMEOUT_SECONDS="${COORDINATION_TIMEOUT_SECONDS:-300}"

echo "Migration complete"
```

## Security Considerations

### Sensitive Variables

Some environment variables may contain sensitive information:

- **Path Variables**: May reveal system structure
- **API Keys**: If APM integrates with external services
- **Security Settings**: Could be exploited if disclosed

### Best Practices

1. **Use .env files** for local development (add to .gitignore)
2. **Use system environment** for production deployment
3. **Validate inputs** for all environment variables
4. **Use least privilege** for path permissions
5. **Regular audits** of environment variable usage

---

**Next Steps**: After configuring environment variables, proceed to [Persona Customization](./customizing-personas.md) or [Voice Notifications](./voice-notifications.md) configuration.