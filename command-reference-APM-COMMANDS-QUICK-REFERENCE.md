# Coherence Commands Quick Reference Guide
## Version 4.2.0 - Complete Command Reference

Quick lookup for all 62 Coherence slash commands. All commands are accessed through Claude Code's slash command interface.

---

## Core Persona Commands (10 commands)

| Command | Purpose | Usage |
|---------|---------|-------|
| `/coherence` | Launch Coherence Orchestrator | Main entry point |
| `/analyst` | Activate Analyst Agent | Research and requirements |
| `/architect` | Activate Architect Agent | System design |
| `/design-architect` | Activate Design Architect | UI/UX design |
| `/dev` | Activate Developer Agent | Code implementation |
| `/developer` | Activate Developer Agent | Alias for `/dev` |
| `/pm` | Activate Product Manager | Product strategy |
| `/po` | Activate Product Owner | Backlog management |
| `/qa` | Activate QA Agent | Quality assurance |
| `/sm` | Activate Scrum Master | Sprint coordination |

---

## Planning Workflow Commands (17 commands)

| Command | Purpose | Category |
|---------|---------|----------|
| `/planning-requirements` | Requirements analysis | Requirements |
| `/planning-brainstorming` | Creative ideation | Analysis |
| `/planning-requirement-validation` | Requirements verification | Validation |
| `/planning-architecture` | Architecture design | Design |
| `/planning-frontend-architecture` | UI/UX architecture | Design |
| `/planning-prd` | Product Requirements Document | Documentation |
| `/planning-epic` | Epic development | Planning |
| `/planning-stories` | User story creation | Planning |
| `/planning-prioritization` | Backlog prioritization | Management |
| `/planning-groom` | Backlog grooming | Management |
| `/planning-stakeholder-review` | Stakeholder analysis | Review |
| `/planning-review` | Code review | Review |
| `/planning-checklist` | Validation checklists | Validation |
| `/planning-course-correction` | Course correction | Management |
| `/planning-next-story` | Next story development | Planning |
| `/planning-business-case` | Business case analysis | Strategy |
| `/planning-project-brief` | Project brief creation | Documentation |
| `/planning-ux-spec` | UX specification | Design |

---

## QA Framework Commands (21 commands)

### Core QA
| Command | Purpose |
|---------|---------|
| `/qa-framework` | Core QA framework |
| `/qa-test-strategy` | Test strategy development |
| `/qa-test-plan` | Test plan creation |
| `/qa-automation-plan` | Test automation planning |

### Advanced QA Analytics
| Command | Purpose |
|---------|---------|
| `/qa-predict` | ML-powered failure prediction |
| `/qa-optimize` | Test execution optimization |
| `/qa-anomaly` | AI-powered anomaly detection |
| `/qa-insights` | Quality insights and analytics |

### Test Execution
| Command | Purpose |
|---------|---------|
| `/qa-test` | Test execution |
| `/qa-run-tests` | Intelligent test execution |
| `/qa-regression-suite` | Regression testing |
| `/qa-monitor-tests` | Real-time test monitoring |

### QA Quality & Reviews
| Command | Purpose |
|---------|---------|
| `/qa-quality-review` | Quality assessment |
| `/qa-acceptance-criteria` | Acceptance criteria definition |

### QA Dashboard & Metrics
| Command | Purpose |
|---------|---------|
| `/qa-test-dashboard` | Web-based test dashboard |
| `/qa-test-metrics` | Test execution metrics |
| `/qa-show-test-status` | Test status check |

---

## Implementation Commands (2 commands)

| Command | Purpose |
|---------|---------|
| `/implementation-sprint` | Sprint coordination |
| `/implementation-library-indexing` | Library documentation |

---

## Documentation Commands (3 commands)

| Command | Purpose |
|---------|---------|
| `/documentation-compliance` | Documentation compliance |
| `/documentation-organize` | Documentation organization |
| `/documentation-shard` | Document processing |

---

## Distribution Commands (3 commands)

| Command | Purpose |
|---------|---------|
| `/distribution-build` | Build distribution package |
| `/distribution-commit` | Git commit automation |
| `/distribution-release` | Create GitHub release |

---

## Utility Commands (6 commands)

| Command | Purpose |
|---------|---------|
| `/handoff` | Hand off to another agent |
| `/switch` | Switch agents with session compaction |
| `/subtask` | Parallel subtask analysis |
| `/personas` | List available personas |
| `/session-note-setup` | Session management setup |
| `/version` | Version management |

---

## AI Enhancement Commands (1 command)

| Command | Purpose |
|---------|---------|
| `/ai-prompt` | AI prompt engineering |

---

## Legacy Commands (2 commands)

| Command | Purpose | Status |
|---------|---------|--------|
| `/ap` | Launch Coherence Orchestrator | Redirects to `/coherence` |
| `/ap_orchestrator` | Launch Coherence Orchestrator | Redirects to `/coherence` |

---

## Common Workflows

### Basic Development
```
/coherence → /analyst → /pm → /architect → /dev → /qa
```

### Planning & Analysis
```
/planning-requirements → /planning-prd → /planning-stories
```

### Quality Assurance
```
/qa-framework → /qa-test-plan → /qa-run-tests
```

### Sprint Management
```
/po → /planning-next-story → /implementation-sprint → /qa-framework
```

---

## Usage Guidelines

### Essential Command Format
- Always use slash prefix: `/command`
- Commands are case-sensitive
- Use exact command names from this reference

### Getting Help
- `/personas` - List all available personas
- `/help` - General help (if available)
- Refer to specific persona guides for detailed usage

**Total Commands: 62 valid slash commands**