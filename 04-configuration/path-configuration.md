# Coherence APM Path Configuration Guide

This guide covers the actual directory structures and file paths in the Coherence APM Framework v4.2.0.

## Path Architecture Overview

Coherence APM uses a simple two-directory structure:

- **.apm/ Directory**: Contains agent voice scripts and TTS management
- **.claude/ Directory**: Contains persona commands and Claude Code integration
- **CLAUDE.md**: Project-level configuration and persona activation

## Core Path Structure

### Actual Coherence APM Directory Layout

```
project_root/
├── .apm/                           # APM framework installation
│   ├── agents/                     # Agent-related files
│   │   ├── voice/                  # Voice notification scripts
│   │   │   ├── speakBase.sh        # Base voice functionality
│   │   │   ├── speakOrchestrator.sh
│   │   │   ├── speakDeveloper.sh
│   │   │   ├── speakArchitect.sh
│   │   │   ├── speakAnalyst.sh
│   │   │   ├── speakQa.sh
│   │   │   ├── speakPm.sh
│   │   │   ├── speakPo.sh
│   │   │   ├── speakSm.sh
│   │   │   └── speakDesignArchitect.sh
│   │   └── scripts/                # TTS management
│   │       ├── tts-manager.sh      # TTS system manager
│   │       ├── configure-tts.sh    # TTS configuration
│   │       ├── notification-manager.sh
│   │       └── tts-providers/      # TTS provider scripts
│   │           ├── system.sh       # System TTS (default)
│   │           ├── piper.sh        # Piper neural TTS
│   │           ├── elevenlabs.sh   # ElevenLabs cloud TTS
│   │           ├── discord.sh      # Discord TTS integration
│   │           └── none.sh         # Disable TTS
│   ├── session_notes/              # Session management (optional)
│   └── rules/                      # Behavioral rules (optional)
├── .claude/                        # Claude Code integration
│   ├── commands/                   # Persona command files
│   │   ├── coherence.md            # Main orchestrator command
│   │   ├── analyst.md              # Business Analyst persona
│   │   ├── architect.md            # System Architect persona
│   │   ├── developer.md            # Developer persona
│   │   ├── pm.md                   # Project Manager persona
│   │   ├── po.md                   # Product Owner persona
│   │   ├── qa.md                   # Quality Assurance persona
│   │   └── sm.md                   # Scrum Master persona
│   └── output-styles/              # Output formatting
│       └── apm-orchestrator.md     # Orchestrator output style
└── CLAUDE.md                       # Project configuration
```

### Path References

Coherence APM uses simple relative paths:

- `.apm/` - APM framework installation directory
- `.claude/` - Claude Code integration directory
- `CLAUDE.md` - Project-level configuration file

No template variables or complex path resolution is required.

## Path Verification

### Check Installation Paths

Verify the installation created proper directories:

```bash
# Check main directories exist
ls -la .apm/
ls -la .claude/
ls CLAUDE.md

# Check voice scripts
ls -la .apm/agents/voice/

# Check TTS providers
ls -la .apm/agents/scripts/tts-providers/

# Check persona commands
ls -la .claude/commands/
```

### Optional Directories

Create additional directories if needed:

```bash
# Create session management (optional)
mkdir -p .apm/session_notes
mkdir -p .apm/session_notes/archive

# Create rules directory (optional)
mkdir -p .apm/rules

# Set permissions
chmod 755 .apm/session_notes
chmod 755 .apm/rules
```

## Common Path Operations

### Testing File Access

```bash
# Test voice script access
.apm/agents/voice/speakOrchestrator.sh "Path test"

# Test TTS manager access
.apm/agents/scripts/tts-manager.sh test

# Test persona commands access
ls .claude/commands/*.md
```

### Troubleshooting Path Issues

#### Issue: Voice scripts not found
```bash
# Check if .apm directory exists
ls -la .apm/

# Check voice scripts directory
ls -la .apm/agents/voice/

# Fix permissions if needed
chmod +x .apm/agents/voice/*.sh
```

#### Issue: Persona commands not loading
```bash
# Check Claude commands directory
ls -la .claude/commands/

# Verify coherence command exists
cat .claude/commands/coherence.md
```

#### Issue: TTS providers not working
```bash
# Check TTS providers directory
ls -la .apm/agents/scripts/tts-providers/

# Test TTS manager
.apm/agents/scripts/tts-manager.sh test

# Check TTS provider permissions
chmod +x .apm/agents/scripts/tts-providers/*.sh
```

## Directory Structure Examples

### Small Project Setup
```
my-project/
├── .apm/
│   └── agents/
│       ├── voice/
│       └── scripts/
├── .claude/
│   └── commands/
└── CLAUDE.md
```

### Full Installation
```
my-project/
├── .apm/
│   ├── agents/
│   │   ├── voice/           # All voice scripts
│   │   └── scripts/         # TTS management
│   ├── session_notes/       # Optional
│   └── rules/              # Optional
├── .claude/
│   ├── commands/           # All persona commands
│   └── output-styles/      # Output formatting
└── CLAUDE.md              # Project configuration
```
