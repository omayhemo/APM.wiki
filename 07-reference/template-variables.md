# Coherence APM Framework v4.2.0 - Template Variables Reference

Template variables reference for the Coherence - Agentic Persona Mapping (APM) framework, focused on actual used variables.

## 📋 Table of Contents

1. [Core Coherence Variables](#core-coherence-variables)
2. [Essential Path Variables](#essential-path-variables)
3. [Project Variables](#project-variables)
4. [Persona Variables](#persona-variables)
5. [Date/Time Variables](#datetime-variables)
6. [TTS Audio Variables](#tts-audio-variables)
7. [Command Interface Variables](#command-interface-variables)

---

## 🏗️ Core Coherence Variables

### Primary System Identifiers

| Variable | Description | Example Value | Actual Usage |
|----------|-------------|---------------|--------------|
| `{{APM_ROOT}}` | Root directory of APM installation | `/path/to/project/.apm` | File paths in scripts and configs |
| `{{PROJECT_ROOT}}` | Root directory of the project | `/path/to/project` | Base path references |
| `{{PROJECT_VERSION}}` | Current framework version | `4.2.0` | Version displays, compatibility |
| `{{CURRENT_DATE}}` | Current date | `2025-08-19` | Documentation timestamps |

### System Architecture

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{EXECUTION_MODE}}` | Current execution mode | `native_subagents` | Performance optimizations |
| `{{PARALLEL_SUPPORT}}` | Parallel execution capability | `true` | Feature availability |
| `{{VOICE_NOTIFICATIONS}}` | Voice notification status | `enabled` | Audio feature controls |
| `{{SESSION_MANAGEMENT}}` | Session management status | `active` | Session feature controls |

---

## 📁 Essential Path Variables

### Primary Directory Structure

| Variable | Description | Actual Path | Usage Context |
|----------|-------------|-------------|---------------|
| `{{APM_ROOT}}` | APM installation root | `.apm/` | Script references, configuration |
| `{{PROJECT_ROOT}}` | Project root directory | `/path/to/project` | Base path for all operations |
| `{{PROJECT_DOCS_PATH}}` | Project documentation | `project_docs/` | Documentation references |

### Coherence Framework Paths

| Variable | Description | Actual Path | Used In |
|----------|-------------|-------------|---------|
| `{{APM_ROOT}}/agents/voice/` | Voice scripts | `.apm/agents/voice/` | TTS system |
| `{{APM_ROOT}}/agents/personas/` | Persona configs | `.apm/agents/personas/` | Agent definitions |
| `{{PROJECT_ROOT}}/.claude/` | Claude integration | `.claude/` | Command system |

---

## 🚀 Project Variables

### Project Metadata

| Variable | Description | Example Value | Usage Context |
|----------|-------------|---------------|---------------|
| `{{PROJECT_NAME}}` | Project name | `ecommerce-platform` | Titles, file names |
| `{{PROJECT_TITLE}}` | Display title | `E-commerce Platform` | Human-readable displays |
| `{{PROJECT_DESCRIPTION}}` | Project description | `Modern e-commerce solution` | Documentation, READMEs |
| `{{PROJECT_AUTHOR}}` | Project author | `Development Team` | Attribution |
| `{{PROJECT_LICENSE}}` | Project license | `MIT` | License references |

### Project Configuration

| Variable | Description | Example Value | Usage Context |
|----------|-------------|---------------|---------------|
| `{{PROJECT_LANGUAGE}}` | Primary language | `JavaScript` | Language-specific configs |
| `{{PROJECT_FRAMEWORK}}` | Primary framework | `React` | Framework-specific setups |
| `{{PROJECT_RUNTIME}}` | Runtime environment | `Node.js 18` | Runtime configurations |
| `{{PROJECT_DATABASE}}` | Database system | `PostgreSQL` | Database configurations |

---

## 👥 Persona Variables

### Core Personas

| Variable | Description | Persona Name | Voice Script |
|----------|-------------|--------------|--------------|
| `{{ORCHESTRATOR_PERSONA}}` | AP Orchestrator | `ap_orchestrator` | `speakOrchestrator.sh` |
| `{{ANALYST_PERSONA}}` | Business Analyst | `analyst` | `speakAnalyst.sh` |
| `{{ARCHITECT_PERSONA}}` | System Architect | `architect` | `speakArchitect.sh` |
| `{{DEVELOPER_PERSONA}}` | Developer | `developer` | `speakDeveloper.sh` |
| `{{QA_PERSONA}}` | QA Engineer | `qa` | `speakQa.sh` |
| `{{PM_PERSONA}}` | Project Manager | `pm` | `speakPm.sh` |
| `{{PO_PERSONA}}` | Product Owner | `po` | `speakPo.sh` |
| `{{SM_PERSONA}}` | Scrum Master | `sm` | `speakSm.sh` |
| `{{DESIGN_ARCHITECT_PERSONA}}` | Design Architect | `design_architect` | `speakDesignArchitect.sh` |

### Persona Configuration Variables

| Variable | Description | Example | Actual Usage |
|----------|-------------|---------|--------------|
| `{{PERSONA_NAME}}` | Current persona name | `developer` | Script references |
| `{{PERSONA_DISPLAY_NAME}}` | Human-readable name | `Developer Agent` | Documentation |
| `{{PERSONA_VOICE_SCRIPT}}` | Voice script filename | `speakDeveloper.sh` | Audio notifications |

---

## 🔊 TTS Audio Variables

### Enhanced Audio System (v4.2.0)

| Variable | Description | Example Value | Usage Context |
|----------|-------------|---------------|---------------|
| `{{TTS_PROVIDER}}` | Active TTS provider | `piper` | Voice configuration |
| `{{VOICE_ENABLED}}` | Voice notifications status | `true` | Feature toggles |
| `{{PLATFORM_TTS}}` | Platform-specific TTS | `espeak` | Platform compatibility |

### Voice Script Variables

| Variable | Description | Example | Used In |
|----------|-------------|---------|---------|
| `{{VOICE_MESSAGE}}` | TTS message content | `Developer activated` | Voice scripts |
| `{{SPEAKER_RATE}}` | Speech rate setting | `150` | TTS configuration |

---

## 📅 Date/Time Variables

### Current Date/Time

| Variable | Description | Example Value | Format |
|----------|-------------|---------------|---------|
| `{{CURRENT_DATE}}` | Current date | `2025-01-15` | YYYY-MM-DD |
| `{{CURRENT_TIME}}` | Current time | `14:30:25` | HH:MM:SS |
| `{{CURRENT_DATETIME}}` | Current date and time | `2025-01-15 14:30:25` | YYYY-MM-DD HH:MM:SS |
| `{{CURRENT_TIMESTAMP}}` | Unix timestamp | `1705327825` | Seconds since epoch |
| `{{CURRENT_ISO_DATE}}` | ISO 8601 date | `2025-01-15T14:30:25Z` | ISO format |

### Session Date/Time

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{SESSION_DATE}}` | Session start date | `2025-01-15` | Session file naming |
| `{{SESSION_TIME}}` | Session start time | `14:30:25` | Session timestamps |
| `{{SESSION_ID}}` | Session identifier | `2025-01-15-14-30-25` | Unique session ID |

### Formatted Dates

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{DATE_YEAR}}` | Current year | `2025` | Year-specific references |
| `{{DATE_MONTH}}` | Current month | `01` | Month-specific references |
| `{{DATE_DAY}}` | Current day | `15` | Day-specific references |
| `{{DATE_READABLE}}` | Human-readable date | `January 15, 2025` | Documentation displays |

---

## ⚙️ Configuration Variables

### APM Configuration

| Variable | Description | Example Value | Config Section |
|----------|-------------|---------------|----------------|
| `{{APM_CONFIG_VERSION}}` | Configuration version | `1.0` | version |
| `{{VOICE_ENABLED}}` | Voice notifications enabled | `true` | features.voice_notifications |
| `{{PARALLEL_ENABLED}}` | Parallel execution enabled | `true` | features.parallel_execution |
| `{{SESSION_ENABLED}}` | Session management enabled | `true` | features.session_management |

### Performance Configuration

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{MAX_PARALLEL_AGENTS}}` | Maximum parallel agents | `8` | Parallel execution limits |
| `{{SESSION_TIMEOUT}}` | Session timeout (minutes) | `120` | Session management |
| `{{VOICE_TIMEOUT}}` | Voice script timeout | `5` | Audio notifications |

### Integration Configuration

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{CLAUDE_CODE_VERSION}}` | Claude Code version | `2.1.0` | Compatibility checks |
| `{{HOOK_ENABLED}}` | Hooks enabled status | `true` | Hook system |
| `{{MCP_PLOPDOCK}}` | MCP Plopdock enabled | `true` | Development server management |

---

## 🔧 Build Variables

### Build Information

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{BUILD_DATE}}` | Build creation date | `2025-01-15` | Build information |
| `{{BUILD_TIME}}` | Build creation time | `14:30:25` | Build information |
| `{{BUILD_VERSION}}` | Build version number | `4.0.0-build.123` | Version tracking |
| `{{BUILD_HASH}}` | Git commit hash | `abc123def456` | Version identification |

### Distribution Variables

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{INSTALLER_VERSION}}` | Installer version | `4.0.0` | Installation tracking |
| `{{DISTRIBUTION_DATE}}` | Distribution creation date | `2025-01-15` | Release information |
| `{{TEMPLATE_VERSION}}` | Template system version | `4.0.0` | Template compatibility |

---

## 🌐 User Environment Variables

### User Information

| Variable | Description | Example Value | Source |
|----------|-------------|---------------|---------|
| `{{USER_NAME}}` | Current user name | `developer` | System environment |
| `{{USER_HOME}}` | User home directory | `/home/developer` | System environment |
| `{{USER_EMAIL}}` | User email address | `dev@company.com` | Git config or environment |

### System Environment

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{OS_TYPE}}` | Operating system | `linux` | Platform-specific logic |
| `{{OS_VERSION}}` | OS version | `Ubuntu 22.04` | Compatibility checks |
| `{{SHELL_TYPE}}` | Shell type | `bash` | Shell-specific scripts |
| `{{TERMINAL_TYPE}}` | Terminal emulator | `gnome-terminal` | Terminal-specific features |

### Development Environment

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{NODE_VERSION}}` | Node.js version | `18.19.0` | Runtime compatibility |
| `{{NPM_VERSION}}` | npm version | `10.2.3` | Package management |
| `{{GIT_VERSION}}` | Git version | `2.40.1` | Version control |
| `{{EDITOR}}` | Default editor | `code` | Editor integration |

---

## 🔄 Dynamic Variables

### Session-Specific Variables

These variables are generated dynamically during session execution:

| Variable | Description | Generated When | Example Value |
|----------|-------------|----------------|---------------|
| `{{ACTIVE_PERSONA}}` | Currently active persona | Persona activation | `developer` |
| `{{SESSION_DURATION}}` | Current session duration | Session updates | `45 minutes` |
| `{{TASKS_COMPLETED}}` | Tasks completed in session | Task completion | `3` |
| `{{CURRENT_OBJECTIVE}}` | Current session objective | Objective setting | `Implement user auth` |

### Context-Aware Variables

| Variable | Description | Context | Example Value |
|----------|-------------|---------|---------------|
| `{{PREVIOUS_PERSONA}}` | Last active persona | Persona handoff | `architect` |
| `{{HANDOFF_REASON}}` | Reason for persona change | Handoff execution | `Architecture complete` |
| `{{SESSION_STATUS}}` | Current session status | Session management | `in_progress` |

---

## 🎯 Usage Patterns

### Common Variable Combinations

#### File Path Construction
```markdown
{{APM_ROOT}}/session_notes/{{SESSION_ID}}-{{PROJECT_NAME}}.md
{{PROJECT_ROOT}}/{{PROJECT_DOCS_PATH}}/{{PERSONA_NAME}}-guide.md
```

#### Display Titles
```markdown
# {{PROJECT_TITLE}} - {{PERSONA_DISPLAY_NAME}} Session
## {{CURRENT_DATE}} - {{SESSION_ID}}
```

#### Configuration References
```json
{
  "version": "{{APM_VERSION}}",
  "project": "{{PROJECT_NAME}}",
  "paths": {
    "root": "{{APM_ROOT}}",
    "personas": "{{APM_PERSONAS_PATH}}"
  }
}
```

### Template Processing Rules

1. **Variable Resolution Order:**
   - System variables first
   - User environment variables
   - Dynamic/session variables last

2. **Fallback Values:**
   - Missing variables default to `{{VARIABLE_NAME}}`
   - Optional variables can have default values
   - Critical variables halt processing if missing

3. **Escaping Rules:**
   - Use `\{{VARIABLE}}` to escape template processing
   - Double braces `{{{{VARIABLE}}}}` for literal double braces

---

## 🔍 Variable Validation

### Required Variables

These variables must be present for APM to function:

- `{{APM_ROOT}}` - APM installation path
- `{{PROJECT_ROOT}}` - Project directory
- `{{APM_VERSION}}` - Framework version
- `{{CURRENT_DATE}}` - Current date

### Optional Variables

These variables have sensible defaults:

- `{{PROJECT_NAME}}` - Defaults to directory name
- `{{PROJECT_DESCRIPTION}}` - Defaults to empty string
- `{{VOICE_ENABLED}}` - Defaults to `true`
- `{{PARALLEL_ENABLED}}` - Defaults to `true`

### Variable Validation Schema

```json
{
  "required_variables": [
    "APM_ROOT",
    "PROJECT_ROOT", 
    "APM_VERSION",
    "CURRENT_DATE"
  ],
  "optional_variables": [
    "PROJECT_NAME",
    "PROJECT_DESCRIPTION",
    "VOICE_ENABLED",
    "PARALLEL_ENABLED"
  ],
  "validation_rules": {
    "path_variables": "must_be_absolute_paths",
    "boolean_variables": "must_be_true_or_false",
    "version_variables": "must_match_semver"
  }
}
```

---

## ⌨️ Command Interface Variables

### Slash Command System (67 Commands)

| Variable | Description | Example Value | Usage |
|----------|-------------|---------------|-------|
| `{{COMMAND_COUNT}}` | Total available commands | `67` | Documentation references |
| `{{COHERENCE_COMMAND}}` | Primary activation command | `/coherence` | Primary interface |
| `{{LEGACY_ALIASES}}` | Backward compatibility aliases | `/ap, /ap_orchestrator` | Legacy support |

### Command Categories

| Variable | Description | Example | Context |
|----------|-------------|---------|---------|
| `{{PERSONA_COMMANDS}}` | Core persona commands | `9` | Persona activation |
| `{{PLANNING_COMMANDS}}` | Planning workflow commands | `12` | Strategic planning |
| `{{QA_COMMANDS}}` | QA framework commands | `8` | Quality assurance |

---

## 🎯 Actually Used Variables Summary

### Critical Variables (Always Required)
- `{{APM_ROOT}}` - Core framework path
- `{{PROJECT_ROOT}}` - Project base path
- `{{PROJECT_VERSION}}` - Version tracking
- `{{CURRENT_DATE}}` - Timestamp references

### Feature Variables (Configuration Dependent)
- `{{VOICE_ENABLED}}` - TTS system toggle
- `{{PERSONA_NAME}}` - Active persona identification
- `{{COMMAND_COUNT}}` - Interface documentation

### Documentation Variables
- `{{PROJECT_DOCS_PATH}}` - Documentation organization
- `{{PERSONA_DISPLAY_NAME}}` - Human-readable references

---

**Template Variable System Version**: v4.2.0 "Enhanced TTS Audio Experience"  
**Last Updated**: August 19, 2025  
**Framework**: Coherence - Agentic Persona Mapping  
**Active Variables**: 15+ essential variables (removed unused aspirational variables)