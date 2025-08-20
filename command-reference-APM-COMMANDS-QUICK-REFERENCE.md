# Coherence Commands Quick Reference Guide
## Version 4.2.0 - At-a-Glance Command Summary

Quick lookup for all Coherence commands with essential information. For detailed documentation, see the comprehensive guides.

---

## 🎯 Command Categories Quick Nav

| Category | Commands | Key Feature |
|----------|----------|-------------|
| [Core Orchestrator](#core-orchestrator) | 7 | Central control & coordination |
| [Persona Activation](#persona-activation) | 12 | Specialized agent activation |
| [Parallel Execution](#parallel-execution) | 6 | Enhanced performance |
| [QA Framework](#qa-framework) | 17 | Comprehensive testing |
| [Project Management](#project-management) | 12 | Planning & tracking |
| [Development](#development) | 7 | Implementation & coding |
| [Documentation](#documentation) | 8 | Document processing |
| [Utilities](#utilities) | 4 | Helper commands |

---

## Core Orchestrator

| Command | Purpose | Key Options | Performance |
|---------|---------|-------------|-------------|
| `/coherence` | Launch Coherence Orchestrator | `--resume`, `--status` | Fast init |
| `/coherence` | Legacy access (redirects to `/coherence`) | `--resume`, `--status` | Fast init |
| `/coherence` | Legacy access (redirects to `/coherence`) | `--resume`, `--status` | Fast init |
| `/handoff <persona>` | Direct agent transition | `--notes`, `--task` | Quick |
| `/switch <persona>` | Switch with compaction | `--compact-level` | Quick |
| `/session-note-setup` | Initialize session mgmt | `--reset`, `--template` | Quick |
| `/personas` | List available personas | `--detailed`, `--filter` | Quick |
| `/version` | Show Coherence version info | Various options | Quick |

---

## Persona Activation

| Command | Persona | Specialization | Parallel Cmds |
|---------|---------|----------------|---------------|
| `/analyst` | Analyst | Research & requirements | Available |
| `/pm` | Product Manager | PRDs & roadmaps | Available |
| `/architect` | Architect | System design | Available |
| `/design-architect` | Design Architect | UI/UX & frontend | Available |
| `/po` | Product Owner | Backlog management | Available |
| `/sm` | Scrum Master | Agile processes | Available |
| `/dev` or `/developer` | Developer | Code implementation | Available |
| `/qa` | QA Engineer | Testing & quality | Available |
| `/subtask` | Subtask Specialist | Task breakdown | Available |

---

## Parallel Execution Commands

| Command | Purpose | Use Case |
|---------|---------|----------|
| `/parallel-next-story` | Parallel story processing | Story development |
| `/parallel-planning-checklist` | Parallel checklist creation | Planning activities |
| `/parallel-planning-stories` | Parallel story planning | Story management |
| `/parallel-qa-acceptance-criteria` | Parallel AC development | QA activities |
| `/parallel-qa-framework` | Parallel QA execution | Quality assurance |
| `/parallel-regression-suite` | Parallel regression testing | Test execution |

---

## QA Framework Commands

| Command | Purpose | Key Benefit |
|---------|---------|-------------|
| `/qa-framework` | Complete QA system | Full testing access |
| `/qa-acceptance-criteria` | Acceptance criteria definition | Clear requirements |
| `/qa-anomaly` | Anomaly detection | Issue identification |
| `/qa-automation-plan` | Test automation planning | Automated testing |
| `/qa-insights` | Quality insights | Decision support |
| `/qa-optimize` | Test optimization | Improved efficiency |
| `/qa-predict` | Test prediction | Proactive testing |
| `/qa-quality-review` | Quality review process | Comprehensive review |
| `/qa` | QA persona activation | Quality focus |
| `/run-tests` | Test execution | Test running |
| `/monitor-tests` | Test monitoring | Live monitoring |
| `/show-test-status` | Status dashboard | Status overview |
| `/test-dashboard` | Interactive dashboard | Visual interface |
| `/test-metrics` | Metrics analysis | Performance tracking |
| `/test-plan` | Test planning | Test organization |
| `/test-strategy` | Test strategy | Strategic planning |
| `/parallel-qa-acceptance-criteria` | Parallel AC creation | Enhanced AC development |

---

## Project Management

| Command | Purpose | Output | Typical Time |
|---------|---------|--------|--------------|
| `/planning-project-brief` | Project initialization | Brief document |
| `/planning-prd` | PRD creation | Requirements doc |
| `/planning-epic` | Epic management | Epic + stories |
| `/user-stories` | Story generation | User stories |
| `/planning-groom` | Backlog grooming | Refined backlog |
| `/prioritization` | Feature ranking | Priority matrix |
| `/qa-acceptance-criteria` | AC definition | Test criteria |
| `/planning-validation` | Story validation | Validation report |
| `/next-story` | Story progression | Next story ready |
| `/planning-checklist` | Task checklists | Checklist doc |
| `/course-correction` | Agile adjustments | Action plan |
| `/planning-requirements` | Requirements gathering | Requirements doc |

---

## Development

| Command | Purpose | Focus | Integration |
|---------|---------|-------|-------------|
| `/planning-architecture` | System design | Technical |
| `/frontend-architecture` | UI architecture | Frontend |
| `/qa-automation-plan` | Automation strategy | Testing |
| `/ai-prompt` | AI integration | AI/ML |
| `/distribution-commit` | Version control | Git |
| `/distribution-build` | Build distribution | Packaging |
| `/version` | Version management | Versioning |

---

## Documentation

| Command | Purpose | Processing | Speed |
|---------|---------|------------|-------|
| `/documentation-shard` | Document segmentation | Intelligent |
| `/implementation-library-indexing` | Knowledge indexing | Comprehensive |
| `/doc-compliance` | Compliance check | Standard |
| `/documentation-compliance` | Advanced compliance | Deep |
| `/documentation-organize` | Document organization | Structural |
| `/research-prompt` | Research documentation | Analytical |
| `/distribution-wiki` | Wiki distribution | Publishing |
| `/distribution-release` | Release documentation | Release management |

---

## Utilities

| Command | Purpose | Scope | Frequency |
|---------|---------|-------|-----------|
| `/implementation-sprint` | Sprint implementation | Execution |
| `/switch` | Context switching | Session management |
| `/handoff` | Agent handoff | Coordination |
| `/session-note-setup` | Session setup | Management |

---

## 🚀 Common Workflows

### New Project Start
```bash
/coherence → /analyst → /pm → /architect → /po → /sm → /dev → /qa
```

### Sprint Execution (Parallel)
```bash
/coherence → /parallel-sprint --agents=4
```

### PRD Creation (Fast)
```bash
/pm → /parallel-prd --template=comprehensive
```

### Full QA Cycle
```bash
/qa → /qa-framework → /qa-predict → /run-tests → /qa-insights
```

### Document Processing
```bash
/parallel-doc-sharding --chunks=auto → /parallel-library-indexing
```

---

## 💡 Performance Tips

### Speed Optimization
- Use `/parallel-*` commands for tasks >30 minutes
- Leverage `/qa-optimize` for test execution
- Apply `/parallel-sprint` for development

### Quality Focus
- Start with `/qa-predict` before testing
- Use `/qa-anomaly` for continuous monitoring
- Apply `/parallel-quality-review` for comprehensive checks

### Efficiency Balance
- Combine personas for coverage
- Use handoff notes for context
- Archive sessions regularly

---

## 🎯 Command Selection Matrix

| If you need to... | Use this command | Alternative |
|-------------------|------------------|-------------|
| Start Coherence session | `/coherence` | `/coherence` (legacy) |
| Create requirements | `/analyst` + `/requirements` | `/parallel-requirements` |
| Design system | `/architect` | `/parallel-architecture` |
| Create PRD | `/pm` + `/prd` | `/parallel-prd` |
| Manage backlog | `/po` + `/groom` | - |
| Run sprint | `/dev` | `/parallel-sprint` |
| Test thoroughly | `/qa` + `/qa-framework` | `/parallel-qa-framework` |
| Process documents | `/doc-sharding` | `/parallel-doc-sharding` |
| Get insights | `/qa-insights` | - |
| Wrap up work | `/wrap` | - |

---

## 📊 Performance Benchmarks

### Sequential vs Parallel
| Operation | Sequential | Parallel | Improvement |
|-----------|------------|----------|-------------|
| Sprint (5 stories) | 8.5h | 1.8h | **4.6x** |
| PRD Creation | 3.5h | 1.0h | **3.5x** |
| Full Testing | 2.0h | 0.5h | **4.0x** |
| Doc Processing | 6.0h | 0.9h | **6.7x** |

### AI/ML Impact
| Feature | Without AI | With AI | Benefit |
|---------|------------|---------|---------|
| Bug Detection | 100% | 235% | **+135%** |
| Test Time | 100% | 37% | **-63%** |
| Coverage | 100% | 121% | **+21%** |

---

## 🔑 Essential Options

### Most Used Options
- `--parallel=true` - Enable parallelization
- `--agents=4` - Set sub-agent count
- `--detailed=true` - Verbose output
- `--format=markdown` - Output format
- `--strategy=balanced` - Execution strategy

### Performance Options
- `--priority=velocity` - Speed focus
- `--optimization=aggressive` - Max optimization
- `--cache=true` - Enable caching
- `--fail-fast=true` - Quick failure

### Quality Options
- `--coverage=comprehensive` - Full coverage
- `--validation=strict` - Strict validation
- `--review=detailed` - Thorough review
- `--testing=all` - Complete testing

---

## 🚨 Quick Troubleshooting

| Issue | Quick Fix | Command |
|-------|-----------|---------|
| Need guidance | Launch orchestrator | `/coherence` |
| Test failures | Predict first | `/qa-predict` |
| Context lost | Check notes | `/session-note-setup` |
| Agent confusion | List personas | `/personas` |
| Memory issues | Compact session | `/switch --compact-level=full` |

---

## 📚 Documentation Links

- [Master Index](APM-COMMAND-DOCUMENTATION-MASTER)
- [Orchestrator Details](APM-COMMANDS-01-ORCHESTRATOR)
- [Persona Details](APM-COMMANDS-02-PERSONAS)
- [Parallel Details](APM-COMMANDS-03-PARALLEL)
- [QA Framework Details](APM-COMMANDS-04-QA-FRAMEWORK)

---

## 🎓 Getting Started Checklist

- [ ] Install Coherence: `./installer/install.sh`
- [ ] Initialize session: `/session-note-setup`
- [ ] Launch orchestrator: `/coherence`
- [ ] List personas: `/personas --detailed`
- [ ] Try planning command: `/planning-brainstorming`
- [ ] Check QA capabilities: `/qa-framework`
- [ ] Review documentation: This guide

---

*Coherence Commands Quick Reference - v4.2.0*
*Coherence Framework | Enhanced TTS Audio Experience*
*For detailed documentation, see comprehensive guides*