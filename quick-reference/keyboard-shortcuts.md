# Coherence APM Framework v4.2.0 - Productivity Accelerators

## Claude Code CLI Shortcuts

### Essential Claude Code Commands
| Shortcut | Command | Purpose |
|----------|---------|---------|
| `Ctrl+C` | Interrupt | Stop current command execution |
| `Ctrl+D` | Exit | Close Claude Code session |
| `Ctrl+L` | Clear | Clear terminal screen |
| `↑/↓` | History | Navigate command history |
| `Tab` | Autocomplete | Complete file/command names |
| `Ctrl+R` | Search | Search command history |

### Coherence Quick Commands
| Input | Purpose | Expanded Function |
|-------|---------|-------------------|
| `/coherence` | Launch orchestrator | Full unified context engineering |
| `/dev` | Developer activation | Coding & implementation |
| `/architect` | System architect | Architecture & design |
| `/qa` | Quality assurance | Testing & validation |
| `/pm` | Project manager | Planning & coordination |

---

## IDE Integration (VS Code / Cursor / WebStorm)

### File Navigation
| Shortcut | Action | Coherence Context |
|----------|--------|-------------------|
| `Ctrl+P` | Quick open file | Access `.apm/` files quickly |
| `Ctrl+Shift+P` | Command palette | Execute IDE commands |
| `Ctrl+Shift+E` | Explorer panel | Navigate project structure |
| `Ctrl+Shift+F` | Search across files | Find code patterns |
| `Ctrl+G` | Go to line | Navigate to specific locations |

### Coherence-Specific File Access
| Shortcut Pattern | Target File | Purpose |
|------------------|-------------|---------|
| `Ctrl+P` → `.apm/CL` | `.apm/CLAUDE.md` | Framework instructions |
| `Ctrl+P` → `backlog` | `project_docs/backlog.md` | Project planning |
| `Ctrl+P` → `session` | `.apm/session_notes/` | Session history |
| `Ctrl+P` → `personas` | `.apm/agents/personas/` | Persona definitions |
| `Ctrl+P` → `commands` | `.claude/commands/` | Available commands |

### Terminal Integration
| Shortcut | Action | Coherence Usage |
|----------|--------|-----------------|
| `Ctrl+`` ` | Toggle terminal | Access Claude Code CLI |
| `Ctrl+Shift+`` ` | New terminal | Multiple Claude sessions |
| `Ctrl+Shift+C` | Copy from terminal | Copy command outputs |
| `Ctrl+Shift+V` | Paste to terminal | Paste commands |

---

## Text Editor Productivity

### Universal Text Editing
| Shortcut | Action | Coherence Application |
|----------|--------|----------------------|
| `Ctrl+A` | Select all | Select session notes |
| `Ctrl+F` | Find | Search in documentation |
| `Ctrl+H` | Replace | Update configurations |
| `Ctrl+Z` | Undo | Revert changes |
| `Ctrl+Y` | Redo | Restore changes |
| `Ctrl+S` | Save | Save session notes |

### Markdown Editing (Session Notes)
| Shortcut | Format | Usage |
|----------|--------|-------|
| `Ctrl+B` | **Bold** | Highlight key points |
| `Ctrl+I` | *Italic* | Emphasize details |
| `Ctrl+K` | `Code` | Format commands |
| `##` + Space | Heading | Section headers |
| `-` + Space | Bullet point | List items |
| `1.` + Space | Numbered list | Sequential steps |

---

## Coherence Workflow Acceleration

### Rapid Persona Switching
```bash
# Pattern: /coherence → /handoff [persona] → work → /handoff [next]
/coherence          # Initialize unified context
/handoff dev        # → Development work
/handoff qa         # → Testing & validation  
/handoff pm         # → Project coordination
/coherence          # → Return to orchestration
```

### Parallel Command Shortcuts
| Need | Quick Command | Performance Benefit |
|------|---------------|-------------------|
| Fast story planning | `/parallel-next-story` | **3x speedup** |
| Rapid testing | `/parallel-qa-framework` | **4x speedup** |
| Quick validation | `/parallel-planning-checklist` | **3x speedup** |
| Fast acceptance criteria | `/parallel-qa-acceptance-criteria` | **3x speedup** |

### Session Management Patterns
```bash
# Quick session templates
/coherence → /handoff po → /handoff dev → /handoff qa    # Feature development
/qa → /qa-anomaly → /handoff dev → /parallel-qa-framework  # Bug resolution
/coherence → /handoff analyst → /handoff po → /handoff sm  # Sprint planning
```

---

## Productivity Optimization

### Command History Acceleration
```bash
# Search for previous Coherence commands
Ctrl+R → /coherence    # Find orchestrator activations
Ctrl+R → /dev          # Find developer sessions
Ctrl+R → /qa           # Find QA sessions
Ctrl+R → /parallel     # Find parallel commands
```

### File Management Efficiency
1. **Bookmark essential files** in your IDE:
   - `.apm/CLAUDE.md` - Framework instructions
   - `project_docs/backlog.md` - Project planning
   - Current session note - Active work context
   - `.claude/commands/coherence.md` - Command reference

2. **Use split screens** for optimal workflow:
   - Left: Active session notes
   - Right: Code implementation
   - Terminal: Claude Code CLI

3. **Quick file switching patterns**:
   - `Ctrl+Tab` - Switch between open files
   - `Alt+Tab` - Switch between applications
   - `Ctrl+W` - Close current file

---

## Advanced Efficiency Patterns

### Coherence Session Optimization
1. **Start with orchestration**: Always begin with `/coherence`
2. **Use parallel commands**: 4-8x performance improvement
3. **Maintain session notes**: Keep context preservation active
4. **Strategic persona handoffs**: Use `/handoff` for complex transitions
5. **Clean session endings**: Return to `/coherence` for closure

### Multi-Session Management
```bash
# Session 1: Planning & Analysis
/coherence → /handoff analyst → /handoff po

# Session 2: Architecture & Design  
/coherence → /handoff architect → /handoff design-architect

# Session 3: Implementation & Testing
/coherence → /handoff dev → /parallel-qa-framework
```

### Context Preservation Shortcuts
| Method | Shortcut Pattern | Context Level | Use Case |
|--------|------------------|---------------|----------|
| Full handoff | `/handoff [persona]` | Complete context | Complex work |
| Quick switch | `/switch [persona]` | Optimized context | Rapid changes |
| Orchestration | `/coherence` | Unified context | Guidance needed |

---

## Development Environment Setup

### Recommended Aliases (Bash/Zsh)
```bash
# Add to ~/.bashrc or ~/.zshrc
alias apm="cd /path/to/project/.apm"
alias sessions="cd /path/to/project/.apm/session_notes"  
alias personas="cd /path/to/project/.apm/agents/personas"
alias commands="cd /path/to/project/.claude/commands"
alias backlog="code /path/to/project/project_docs/backlog.md"
alias claude-notes="code /path/to/project/.apm/session_notes/"
```

### VS Code Extensions (Recommended)
| Extension | Purpose | Coherence Benefit |
|-----------|---------|-------------------|
| Markdown All in One | Session note editing | Enhanced documentation |
| GitLens | Git integration | Version control visibility |
| File Utils | File management | Quick file operations |
| Terminal | Integrated terminal | Claude Code CLI access |

---

## Error Recovery & Troubleshooting

### Common Issues & Quick Fixes
| Issue | Quick Fix | Keyboard Shortcut |
|-------|-----------|-------------------|
| Lost context | `/coherence` | `Ctrl+L` then type command |
| Command not found | Check spelling | `↑` to recall, edit |
| Session frozen | Force interrupt | `Ctrl+C` |
| Wrong persona | Switch context | `/handoff [correct-persona]` |
| Missing files | Check path | `Ctrl+P` to quick open |

### Recovery Patterns
```bash
# Context recovery
/coherence                    # Reset to orchestrator
/handoff [last-known-persona] # Resume where left off

# Session recovery
Ctrl+C                       # Stop current process
/coherence                   # Reinitialize
```

---

## Performance Monitoring

### Efficiency Metrics to Track
1. **Command execution time** - Monitor performance improvements
2. **Context switching frequency** - Optimize workflow patterns  
3. **Parallel command usage** - Maximize 4-8x speed benefits
4. **Session completion rate** - Measure workflow effectiveness

### Quick Performance Checks
```bash
# Verify parallel command availability
/parallel-qa-framework       # Should be 4x faster than /qa-framework
/parallel-next-story         # Should be 3x faster than /next-story

# Check persona response speed
/dev                         # Should activate immediately
/handoff qa                  # Should preserve full context
```

---

## Critical Productivity Rules

### ✅ **Essential Practices**
1. **Always use slash commands** - `/command` format required for optimal performance
2. **Leverage parallel commands** - 4-8x faster execution for supported operations
3. **Maintain session continuity** - Use proper handoff methods
4. **Keep session notes active** - Essential for context preservation
5. **Start with orchestration** - `/coherence` provides unified guidance

### ❌ **Productivity Killers**
1. Natural language activation - "Act as..." (4.6x slower)
2. Skipping orchestration - Missing unified context
3. Improper handoffs - Losing session state
4. Ignoring parallel commands - Missing performance gains
5. Poor file organization - Inefficient navigation

---

## Quick Reference Card

### **Essential Commands**
```bash
/coherence              # Start unified orchestration
/handoff [persona]      # Full context transition
/switch [persona]       # Quick context switch
/parallel-qa-framework  # 4x faster testing
/parallel-next-story    # 3x faster planning
```

### **Key Shortcuts**
```bash
Ctrl+P                  # Quick file open
Ctrl+R                  # Command history search
Ctrl+C                  # Interrupt execution
↑/↓                     # Navigate history
Tab                     # Autocomplete
```

---
**Productivity Focus** | **67 Commands Available** | **Up to 4-8x Performance** | **11 Expert Personas**

*Coherence APM Framework v4.2.0 - Unified Context Engineering*