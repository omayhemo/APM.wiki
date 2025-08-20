# APM Configuration Guide

This directory contains comprehensive configuration guides for the Agentic Persona Mapping (APM) framework.

## Configuration Overview

The APM framework provides extensive configuration options to customize:

- **Environment Variables**: Control behavior, paths, and integrations
- **Persona Definitions**: Modify agent behaviors and capabilities
- **Voice Notifications**: Configure audio alerts and notifications
- **Path Structures**: Customize directory layouts and file locations
- **Development Integration**: Configure MCP Plopdock and development tools

## Configuration File Locations

### Core Configuration
- **Claude Configuration**: `.claude/commands/coherence.md` (primary command)
- **Claude Settings**: `.claude/settings.json` (optional)
- **Project Root**: `CLAUDE.md` (project configuration)

### Persona Configuration
- **Master Definitions**: Installer templates in `payload/personas/_master/*.persona.json`
- **Generated Commands**: `.claude/commands/` (persona command files)
- **Voice Scripts**: `.apm/agents/voice/` (after installation)

### Voice Configuration
- **Voice Scripts**: `.apm/agents/voice/speakPersona.sh`
- **TTS Providers**: `.apm/agents/scripts/tts-providers/`
- **TTS Manager**: `.apm/agents/scripts/tts-manager.sh`

### Session Management
- **Session Notes**: `.apm/session_notes/` (if configured)
- **Rules**: `.apm/rules/` (if configured)
- **Archive**: `.apm/session_notes/archive/` (if configured)

## Configuration Guides

### 📋 [Initial Setup Guide](./initial-setup.md)
Complete first-time configuration walkthrough for new APM installations.

### 🔧 [Environment Variables Guide](./environment-variables.md)
Comprehensive reference for all environment variables and their effects.

### 👤 [Persona Customization Guide](./customizing-personas.md)
Learn how to modify existing personas and create new ones.

### 🔊 [Voice Notifications Guide](./voice-notifications.md)
Configure audio alerts and voice feedback systems.

### 📁 [Path Configuration Guide](./path-configuration.md)
Customize directory structures and file locations.

## Quick Configuration Checklist

### Essential Setup
- [ ] Run installer from distribution package
- [ ] Verify `.apm/` and `.claude/` directories are created
- [ ] Set up voice notifications (optional but recommended)
- [ ] Test configuration with `coherence` or `/coherence` command
- [ ] Verify TTS providers are properly configured

### Advanced Configuration
- [ ] Configure TTS provider preferences (piper, elevenlabs, system, discord, none)
- [ ] Customize persona voice characteristics
- [ ] Set up project-specific persona behaviors
- [ ] Configure voice notification settings
- [ ] Set up session management (if needed)

## Configuration Validation

To validate your configuration:

```bash
# Test basic APM functionality
# In Claude Code, run: coherence

# Verify voice notifications (after installation)
.apm/agents/voice/speakOrchestrator.sh "Configuration test"

# Check TTS system
.apm/agents/scripts/tts-manager.sh test
```

## Common Configuration Issues

### Path Issues
- **Symptom**: Commands fail with "file not found"
- **Solution**: Verify `.apm/` and `.claude/` directories exist in project root

### Persona Loading Issues
- **Symptom**: Personas don't activate properly
- **Solution**: Verify coherence command loads and persona files exist in `.claude/commands/`

### Voice Notification Issues
- **Symptom**: No audio feedback from agents
- **Solution**: Check TTS provider configuration and voice script permissions in `.apm/agents/voice/`

### Session Management Issues
- **Symptom**: Session notes not saving or loading
- **Solution**: Verify `.apm/session_notes/` directory exists and has write permissions

## Environment-Specific Configuration

### Development Environment
- Enable debug logging
- Use development voice scripts
- Configure rapid persona switching

### Production Environment
- Disable debug output
- Use production-optimized paths
- Enable comprehensive logging

### Team Environment
- Shared configuration repository
- Standardized persona definitions
- Centralized voice notification settings

## Support and Troubleshooting

For configuration support:

1. **Check Installation**: Verify `.apm/` and `.claude/` directories exist
2. **Test TTS System**: Use `.apm/agents/scripts/tts-manager.sh test`
3. **Review Documentation**: Each configuration area has detailed guides
4. **Test Incrementally**: Validate each configuration section separately

## Version Compatibility

This configuration guide is for Coherence APM Framework v4.2.0. Key features:

- **v4.2.0**: Enhanced TTS Audio Experience with multiple providers
- **v4.1.5**: Unified coherence command system
- **v4.0.0+**: Native sub-agent architecture, unified persona system

---

**Next Steps**: Start with the [Initial Setup Guide](./initial-setup.md) for first-time configuration.