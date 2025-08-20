# Coherence APM Framework v4.2.0 Troubleshooting Guide

This section provides comprehensive troubleshooting resources for the Coherence - Agentic Persona Mapping (APM) Framework v4.2.0. If you're experiencing issues, start here to find solutions quickly.

## 📚 Available Troubleshooting Resources

### 🔧 [Common Issues](common-issues.md)
Most frequently encountered problems and their solutions, including:
- `/coherence` command execution failures
- Persona activation issues (11 personas: AP, Analyst, Architect, Design-Architect, Developer, PM, PO, QA, SM, plus dev/ap_orchestrator legacy)
- Session management problems
- TTS voice notification issues (5 providers: system, piper, elevenlabs, discord, none)

### 🚀 [Installation Issues](installation-issues.md)
Installation and setup troubleshooting for:
- Failed installations with current .apm/ and .claude/ structure
- Permission problems
- Path configuration issues
- Environment setup errors

### ⚡ [Performance Issues](performance-issues.md)
Resolving performance-related problems:
- Slow command execution (67 total commands)
- Memory usage problems
- Resource optimization
- Native sub-agent performance

### 🤖 [Agent Issues](agent-issues.md)
Agent-specific problems and fixes:
- Persona activation failures
- TTS voice notification problems (5 providers)
- Session handoff issues
- Agent behavior inconsistencies
- Coherence orchestrator troubleshooting

### 🔍 [Diagnostic Tools](diagnostic-tools.md)
Built-in diagnostic and debugging tools:
- Health check commands
- Log analysis tools
- System diagnostics
- Debug modes

## 🆘 Quick Start Troubleshooting

### Step 1: Identify the Problem
1. **What were you trying to do?** - Note the exact command or operation
2. **What happened instead?** - Document the error message or unexpected behavior
3. **When did it start?** - Note if this worked before or is a new issue

### Step 2: Basic Diagnostics
Run these commands to gather basic system information:

```bash
# Check Coherence APM installation
ls -la /mnt/c/Code/agentic-persona-mapping/.apm/

# Verify directory structure
ls -la /mnt/c/Code/agentic-persona-mapping/.apm/agents/
ls -la /mnt/c/Code/agentic-persona-mapping/.apm/session_notes/

# Check Claude commands
ls -la /mnt/c/Code/agentic-persona-mapping/.claude/commands/

# Check TTS providers
ls -la /mnt/c/Code/agentic-persona-mapping/.apm/agents/scripts/tts-providers/
```

### Step 3: Find Your Issue
Navigate to the most relevant troubleshooting guide:
- **Installation problems** → [Installation Issues](installation-issues.md)
- **Command not working** → [Common Issues](common-issues.md)
- **Slow performance** → [Performance Issues](performance-issues.md)
- **Agent behavior** → [Agent Issues](agent-issues.md)

## 🔍 Before You Begin

### Information to Gather
Before troubleshooting, collect:
- **Operating System**: Windows, macOS, Linux (distribution)
- **Coherence APM Version**: v4.2.0 (Enhanced TTS Audio Experience)
- **Project Path**: /mnt/c/Code/agentic-persona-mapping
- **Error Messages**: Complete error text, not just snippets
- **Recent Changes**: Any recent installations or configuration changes

### Environment Check
Verify your environment:

```bash
# Check Claude Code installation
claude --version

# Verify Coherence APM structure
ls -la /mnt/c/Code/agentic-persona-mapping/.apm/
ls -la /mnt/c/Code/agentic-persona-mapping/.claude/

# Check coherence command availability
ls -la /mnt/c/Code/agentic-persona-mapping/.claude/commands/coherence.md

# Test TTS system
bash /mnt/c/Code/agentic-persona-mapping/.apm/agents/voice/speakOrchestrator.sh "Test"
```

## 📋 Troubleshooting Workflow

### 1. Quick Fixes (2 minutes)
- Restart your terminal/command prompt
- Check if files exist in the expected locations
- Verify basic Coherence APM structure: `ls /mnt/c/Code/agentic-persona-mapping/.apm/`
- Test coherence command: `/coherence` (should activate orchestrator)

### 2. Common Solutions (5 minutes)
- Review [Common Issues](common-issues.md) for your specific problem
- Check file permissions and ownership
- Verify environment variables are set correctly

### 3. Deep Diagnostics (10+ minutes)
- Run diagnostic tools from [Diagnostic Tools](diagnostic-tools.md)
- Examine log files for detailed error information
- Test with minimal configuration to isolate the problem

### 4. Advanced Troubleshooting
- Check system resource usage (CPU, memory, disk space)
- Review recent system or software updates
- Test in a clean environment if possible

## 🆘 Getting Help

### Self-Service Resources
1. **Search this documentation** - Use Ctrl+F to search within pages
2. **Check logs** - Most issues leave traces in log files
3. **Review recent changes** - Often issues follow configuration changes

### When to Seek Support
Contact support when:
- You've followed the troubleshooting guides without success
- You encounter critical system errors
- Data loss or corruption is suspected
- Security-related issues are identified

### Information to Include in Support Requests
- **Coherence APM Version**: v4.2.0 (Enhanced TTS Audio Experience)
- **Operating System**: Full version information
- **Error Messages**: Complete, unedited error text
- **Steps to Reproduce**: Exact sequence that triggers the problem
- **Environment Details**: Relevant configuration and setup information
- **Troubleshooting Attempted**: List what you've already tried
- **Command Used**: Exact command (e.g., `/coherence`, `/analyst`, etc.)

## 🔧 Emergency Procedures

### System Recovery
If Coherence APM becomes completely unresponsive:

1. **Stop all processes**:
   ```bash
   pkill -f "claude"
   ```

2. **Check for corrupted files**:
   ```bash
   find /mnt/c/Code/agentic-persona-mapping/.apm/ -name "*.md" -exec head -1 {} \;
   ```

3. **Reset session state**:
   ```bash
   # Archive current session if it exists
   mv /mnt/c/Code/agentic-persona-mapping/.apm/session_notes/session_notes.md \
      /mnt/c/Code/agentic-persona-mapping/.apm/session_notes/pre_compact_archive/
   ```

4. **Restart cleanly**:
   ```bash
   cd /mnt/c/Code/agentic-persona-mapping
   /coherence
   ```

### Backup and Recovery
- **Session Notes**: Located in `/mnt/c/Code/agentic-persona-mapping/.apm/session_notes/`
- **Personas**: Located in `/mnt/c/Code/agentic-persona-mapping/.apm/agents/personas/`
- **TTS Scripts**: Located in `/mnt/c/Code/agentic-persona-mapping/.apm/agents/voice/`
- **Commands**: Located in `/mnt/c/Code/agentic-persona-mapping/.claude/commands/`

---

## 📚 Related Documentation

- [Installation Guide](../01-getting-started/installation-verification.md)
- [Command Reference](../04-commands/README.md)
- [Configuration Guide](../05-configuration/README.md)

---

*Last Updated: 2025-08-19*
*Coherence APM Framework v4.2.0 - Enhanced TTS Audio Experience*