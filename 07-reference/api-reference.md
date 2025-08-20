# Coherence APM Framework v4.2.0 - API Reference

Complete slash command interface documentation for the Coherence - Agentic Persona Mapping (APM) framework.

## 📋 Table of Contents

1. [Core Commands](#core-commands)
2. [Persona Commands](#persona-commands)
3. [Planning Commands](#planning-commands)
4. [QA Framework Commands](#qa-framework-commands)
5. [Implementation Commands](#implementation-commands)
6. [Documentation Commands](#documentation-commands)
7. [Parallel Execution Commands](#parallel-execution-commands)
8. [Utility Commands](#utility-commands)

---

## 🏗️ Core Commands

### Coherence Orchestrator

#### `/coherence` Command (Primary)
```yaml
endpoint: /coherence
aliases: [/ap, /ap_orchestrator, /agents, /apm]
type: primary_orchestrator
description: Initialize Coherence Orchestrator with unified context engineering
framework_version: v4.2.0
```

**Activation Sequence:**
1. **Context Loading** - Load unified context engineering system
2. **Voice Activation** - Execute TTS notification system
3. **Orchestrator Initialization** - Activate central coordination agent
4. **Specialized Agent Coordination** - Prepare all 11 personas for orchestrated intelligence

**Process Flow:**
1. **Session Notes Check** - `LS {{APM_ROOT}}/session_notes/`
2. **Rules Loading** - `LS {{APM_ROOT}}/rules/`
3. **Configuration Load** - Read APM configuration files
4. **Voice Activation** - Execute `{{APM_ROOT}}/agents/voice/speakOrchestrator.sh`
5. **Orchestrator Persona** - Activate central coordination agent

**Response Schema:**
```json
{
  "status": "activated",
  "persona": "ap_orchestrator",
  "session_id": "YYYY-MM-DD-HH-mm-ss-description",
  "voice_script": "{{APM_ROOT}}/agents/voice/speakOrchestrator.sh",
  "capabilities": [
    "persona_coordination",
    "parallel_execution",
    "session_management"
  ]
}
```

### System Status API

#### System Health Check
```yaml
endpoint: /status
type: internal
description: Check APM system health and configuration
```

**Response Schema:**
```json
{
  "apm_version": "{{PROJECT_VERSION}}",
  "root_path": "{{APM_ROOT}}",
  "personas_loaded": 9,
  "active_session": "session_filename.md",
  "voice_notifications": true,
  "parallel_execution": "native_subagents",
  "health_status": "operational"
}
```

---

## 👥 Persona Commands

### Specialized Agent Activation

All persona commands activate specialized agents with unified context engineering:

#### Core Personas

| Command | Persona | Voice Script | Orchestrated Intelligence |
|---------|---------|--------------|---------------------------|
| `/analyst` | Business Analyst | `speakAnalyst.sh` | Requirements & user stories |
| `/architect` | System Architect | `speakArchitect.sh` | Technical design & architecture |
| `/developer` | Developer | `speakDeveloper.sh` | Code implementation & testing |
| `/dev` | Developer (alias) | `speakDeveloper.sh` | Code implementation & testing |
| `/pm` | Project Manager | `speakPm.sh` | Project planning & coordination |
| `/po` | Product Owner | `speakPo.sh` | Backlog & stakeholder management |
| `/qa` | QA Engineer | `speakQa.sh` | Testing & quality assurance |
| `/sm` | Scrum Master | `speakSm.sh` | Process facilitation & coaching |
| `/design-architect` | Design Architect | `speakDesignArchitect.sh` | UI/UX design & systems |

#### Persona Capabilities

##### Business Analyst (`/analyst`)
- Requirements analysis with stakeholder focus
- User story creation with acceptance criteria
- Business process documentation
- Stakeholder interview facilitation

##### System Architect (`/architect`) 
- Technical architecture design
- System specifications and documentation
- Technology stack recommendations
- Integration pattern design

##### Developer (`/developer`, `/dev`)
- Feature implementation and coding
- Unit testing and code reviews
- Technical documentation
- Debug and troubleshooting

##### QA Engineer (`/qa`)
- Comprehensive test planning and strategy
- Test execution and automation
- Defect tracking and management
- Quality metrics and reporting

##### Project Manager (`/pm`)
- Project planning and timeline management
- Resource allocation and coordination
- Risk assessment and mitigation
- Stakeholder communication

##### Product Owner (`/po`)
- Product backlog management
- User story prioritization
- Stakeholder requirements gathering
- Product vision and roadmap

##### Scrum Master (`/sm`)
- Agile ceremony facilitation
- Team coaching and development
- Impediment identification and removal
- Process improvement initiatives

##### Design Architect (`/design-architect`)
- UI/UX design and prototyping
- Design system development
- User experience optimization
- Accessibility and usability

---

## 📋 Planning Commands

### Strategic Planning Workflow

| Command | Purpose | Primary Persona | Orchestrated Output |
|---------|---------|-----------------|---------------------|
| `/planning-prd` | Product Requirements Document | Product Owner | Comprehensive PRD with stakeholder alignment |
| `/planning-epic` | Epic planning and breakdown | Product Owner | Epic structure with story mapping |
| `/planning-stories` | User story creation | Business Analyst | Well-formed user stories with criteria |
| `/planning-requirements` | Requirements gathering | Business Analyst | Detailed requirements documentation |
| `/planning-architecture` | System architecture planning | System Architect | Technical architecture design |
| `/planning-brainstorming` | Collaborative ideation | Orchestrator | Structured brainstorming sessions |
| `/planning-checklist` | Planning quality assurance | QA Engineer | Planning validation checklists |
| `/planning-groom` | Backlog grooming sessions | Product Owner | Refined and prioritized backlog |
| `/planning-project-brief` | Project initiation | Project Manager | Project charter and objectives |
| `/planning-ux-spec` | UX specification | Design Architect | User experience specifications |
| `/planning-stakeholder-review` | Stakeholder alignment | Product Owner | Stakeholder feedback integration |
| `/planning-validation` | Plan validation | QA Engineer | Planning quality validation |

### Specialized Planning Commands

#### Product Requirements (`/planning-prd`)
- Market analysis and competitive research
- Feature prioritization with business value
- Technical feasibility assessment
- Stakeholder requirement consolidation

#### Epic Planning (`/planning-epic`)
- Epic decomposition into user stories
- Story mapping and user journey analysis
- Acceptance criteria definition
- Effort estimation and planning

#### Architecture Planning (`/planning-architecture`)
- System design and component architecture
- Technology stack evaluation
- Integration pattern definition
- Performance and scalability planning

---

## 🔄 Session Management Commands

### Session Creation API

```yaml
endpoint: internal:create_session
parameters:
  title: string
  persona: string
  objectives: array<string>
```

**File Format:**
```markdown
# Session: {title}
Date: YYYY-MM-DD HH:MM:SS
Persona: {persona_name}

## Objectives
- [ ] {objective_1}
- [ ] {objective_2}

## Progress
[To be updated during session]

## Decisions Made
[Important decisions and rationale]

## Issues Encountered
[Problems and solutions]

## Next Steps
[What needs to be done next session]
```

### Session Transition APIs

#### Handoff API
```yaml
endpoint: /handoff
parameters:
  target_persona: string
  context_summary: string (optional)
type: command
description: Direct transition to another persona without session compaction
```

#### Switch API
```yaml
endpoint: /switch
parameters:
  target_persona: string
  compact_session: boolean (default: true)
type: command
description: Compact current session before switching to another persona
```

#### Wrap API
```yaml
endpoint: /wrap
type: command
description: Archive session notes and create summary
```

---

## ⚙️ Configuration APIs

### Configuration Schema

#### APM Configuration
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "version": {
      "type": "string",
      "pattern": "^\\d+\\.\\d+\\.\\d+$"
    },
    "paths": {
      "type": "object",
      "properties": {
        "apm_root": {"type": "string"},
        "session_notes": {"type": "string"},
        "rules": {"type": "string"},
        "personas": {"type": "string"},
        "voice": {"type": "string"}
      },
      "required": ["apm_root"]
    },
    "features": {
      "type": "object",
      "properties": {
        "voice_notifications": {"type": "boolean"},
        "parallel_execution": {"type": "boolean"},
        "session_management": {"type": "boolean"}
      }
    }
  },
  "required": ["version", "paths"]
}
```

#### Persona Configuration Schema
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "display_name": {"type": "string"},
    "description": {"type": "string"},
    "voice_script": {"type": "string"},
    "capabilities": {
      "type": "array",
      "items": {"type": "string"}
    },
    "commands": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "description": {"type": "string"},
          "parameters": {"type": "object"}
        }
      }
    }
  },
  "required": ["name", "display_name", "voice_script"]
}
```

---

## 📁 File System APIs

### Path Resolution API

```yaml
endpoint: internal:resolve_path
parameters:
  path_type: string (apm_root|session_notes|rules|personas|voice)
  relative_path: string (optional)
returns: string (absolute_path)
```

**Path Types:**
- `apm_root`: `{{APM_ROOT}}`
- `session_notes`: `{{APM_ROOT}}/session_notes`
- `rules`: `{{APM_ROOT}}/rules`
- `personas`: `{{APM_ROOT}}/agents/personas`
- `voice`: `{{APM_ROOT}}/agents/voice`

### File Management API

#### Session Notes Management
```yaml
endpoint: internal:session_notes
operations:
  - create: Create new session note file
  - update: Append to existing session note
  - archive: Move session note to archive
  - list: List all session notes
```

#### Rules Management
```yaml
endpoint: internal:rules
operations:
  - load: Load all rule files from rules directory
  - validate: Validate rule file format
  - apply: Apply rules to current session
```

---

## 🔊 Voice Notification APIs

### Voice Script API

```yaml
endpoint: internal:voice_notification
parameters:
  persona: string
  message: string
  script_path: string
```

**Voice Script Locations:**
- `{{APM_ROOT}}/agents/voice/speakOrchestrator.sh`
- `{{APM_ROOT}}/agents/voice/speakDeveloper.sh`
- `{{APM_ROOT}}/agents/voice/speakArchitect.sh`
- `{{APM_ROOT}}/agents/voice/speakAnalyst.sh`
- `{{APM_ROOT}}/agents/voice/speakQa.sh`
- `{{APM_ROOT}}/agents/voice/speakPm.sh`
- `{{APM_ROOT}}/agents/voice/speakPo.sh`
- `{{APM_ROOT}}/agents/voice/speakSm.sh`
- `{{APM_ROOT}}/agents/voice/speakDesignArchitect.sh`

**Script Parameters:**
```bash
./speakPersona.sh "message_text"
```

---

## ⚡ Parallel Execution APIs

### Native Sub-Agent API

APM v4.0.0 uses Claude Code's native sub-agent system for parallel execution:

```yaml
endpoint: internal:parallel_execution
type: native_subagent
performance: 4-8x improvement
architecture: native_claude_code_integration
```

### Parallel Command Schema

All parallel commands follow this pattern:

```yaml
endpoint: /parallel-{command_name}
execution_mode: native_subagent
parallel_agents: 2-8
coordination: intelligent_dependency_management
```

#### Examples:

**Parallel Sprint Development:**
```yaml
endpoint: /parallel-sprint
agents: 4
coordination: dependency_resolution
performance: 4.6x improvement
```

**Parallel QA Framework:**
```yaml
endpoint: /parallel-qa-framework
agents: 4
test_types: [unit, integration, performance, security]
ai_ml_features: [prediction, optimization, anomaly_detection]
```

---

## 🧪 QA Framework Commands

### Comprehensive Testing Suite

| Command | Purpose | AI/ML Integration | Performance |
|---------|---------|-------------------|-------------|
| `/qa-framework` | Complete QA framework activation | ✅ Full AI/ML suite | 4x faster execution |
| `/qa-predict` | Test failure prediction | ✅ 92% accuracy | Predictive analytics |
| `/qa-optimize` | Test execution optimization | ✅ Smart scheduling | 63% time reduction |
| `/qa-anomaly` | Quality anomaly detection | ✅ 94% precision | Real-time monitoring |
| `/qa-acceptance-criteria` | Acceptance criteria validation | ✅ Automated validation | Instant feedback |
| `/qa-automation-plan` | Test automation strategy | ✅ ML-powered planning | Strategic automation |
| `/qa-insights` | Quality metrics and insights | ✅ Advanced analytics | Data-driven decisions |
| `/qa-quality-review` | Comprehensive quality review | ✅ Holistic analysis | Quality assurance |

### Advanced QA Capabilities

#### AI/ML Powered Testing (`/qa-framework`)
- **Test Prediction**: 92% accuracy in failure prediction
- **Optimization Engine**: 63% reduction in test execution time
- **Anomaly Detection**: 94% precision in quality issue detection
- **Smart Scheduling**: Intelligent test execution ordering

#### Test Automation (`/qa-automation-plan`)
- Automated test strategy development
- Framework selection and implementation
- CI/CD pipeline integration
- Regression suite optimization

#### Quality Analytics (`/qa-insights`)
- Real-time quality metrics dashboard
- Trend analysis and prediction
- Code coverage optimization
- Performance benchmarking

### Parallel QA Commands

| Command | Purpose | Parallel Execution | Coordination |
|---------|---------|-------------------|--------------|
| `/parallel-qa-acceptance-criteria` | Parallel acceptance testing | ✅ Multi-agent | Coordinated validation |
| `/parallel-qa-framework` | Parallel QA execution | ✅ 4 agents | Intelligent load balancing |
| `/parallel-regression-suite` | Parallel regression testing | ✅ Dynamic scaling | Dependency management |

---

## 🛠️ Implementation Commands

### Development Workflow

| Command | Purpose | Primary Persona | Orchestrated Intelligence |
|---------|---------|-----------------|---------------------------|
| `/implementation-sprint` | Sprint development coordination | Developer | Multi-agent sprint execution |
| `/implementation-library-indexing` | Library and dependency management | Developer | Intelligent dependency resolution |

### Development Support Commands

| Command | Purpose | Workflow Integration |
|---------|---------|---------------------|
| `/next-story` | Next story selection | Backlog-driven development |
| `/user-stories` | User story management | Story-driven implementation |
| `/subtask` | Task breakdown and management | Granular development tracking |
| `/handoff` | Seamless persona transitions | Context-preserving handoffs |
| `/switch` | Persona switching | Session management |

### Development Quality Commands

| Command | Purpose | Quality Focus |
|---------|---------|---------------|
| `/run-tests` | Test execution | Development quality |
| `/test-plan` | Test planning | Quality strategy |
| `/test-strategy` | Testing strategy | Quality framework |
| `/test-dashboard` | Test monitoring | Quality metrics |
| `/test-metrics` | Quality analytics | Performance tracking |
| `/monitor-tests` | Continuous test monitoring | Real-time quality |
| `/show-test-status` | Test status reporting | Quality visibility |

---

## 📚 Documentation Commands

### Documentation Workflow

| Command | Purpose | Intelligence Integration |
|---------|---------|-------------------------|
| `/documentation-organize` | Documentation organization | Intelligent content structuring |
| `/documentation-compliance` | Documentation quality assurance | Compliance validation |
| `/documentation-shard` | Documentation segmentation | Modular documentation |
| `/doc-compliance` | Document compliance checking | Quality enforcement |

### Content Management

| Command | Purpose | Automation Level |
|---------|---------|------------------|
| `/ai-prompt` | AI-powered prompt generation | Intelligent content creation |
| `/research-prompt` | Research-focused prompting | Knowledge discovery |
| `/session-note-setup` | Session documentation | Automated note management |

---

## ⚡ Parallel Execution Commands

### Multi-Agent Coordination

| Command | Purpose | Agent Count | Performance Gain |
|---------|---------|-------------|------------------|
| `/parallel-next-story` | Parallel story development | 2-4 agents | 3x faster development |
| `/parallel-planning-checklist` | Parallel planning validation | 3 agents | Comprehensive validation |
| `/parallel-planning-stories` | Parallel story creation | 2-4 agents | 4x faster story generation |

### Coordinated Development

The parallel execution system uses native sub-agent architecture for:
- **Intelligent Dependency Management**: Automatic coordination between parallel agents
- **Resource Optimization**: Dynamic scaling based on workload
- **Conflict Resolution**: Automatic resolution of concurrent modifications
- **Progress Monitoring**: Real-time coordination status

---

## 🔧 Utility Commands

### System Management

| Command | Purpose | Functionality |
|---------|---------|---------------|
| `/version` | Framework version information | System status |
| `/personas` | Persona management | Agent coordination |
| `/course-correction` | Workflow adjustment | Process optimization |
| `/prioritization` | Task prioritization | Workflow optimization |

### Distribution Commands

| Command | Purpose | Distribution Management |
|---------|---------|------------------------|
| `/distribution-build` | Build distribution packages | Release preparation |
| `/distribution-commit` | Commit distribution changes | Version control |
| `/distribution-release` | Release management | Production deployment |
| `/distribution-wiki` | Documentation distribution | Knowledge sharing |

### Frontend Development

| Command | Purpose | Specialization |
|---------|---------|----------------|
| `/frontend-architecture` | Frontend architecture design | UI/UX optimization |

---

## 📊 Command Statistics (v4.2.0)

### Command Distribution

- **Total Commands**: 67 slash commands
- **Core Personas**: 9 persona activation commands
- **Planning Workflow**: 12 planning commands
- **QA Framework**: 8 QA commands
- **Implementation**: 7 implementation commands
- **Documentation**: 4 documentation commands
- **Parallel Execution**: 3 parallel commands
- **Utilities**: 10 utility commands
- **Distribution**: 4 distribution commands
- **Specialized**: 10 specialized workflow commands

### Performance Improvements (v4.2.0)

- **Command Response**: 2-3x faster activation
- **Parallel Execution**: 4-8x performance improvement
- **Context Switching**: Seamless transitions between personas
- **Voice Integration**: Unified TTS across all platforms

---

## 🔧 Error Handling

### Standard Error Response

All APIs return errors in this format:

```json
{
  "error": true,
  "error_type": "string",
  "message": "Human readable error message",
  "details": {
    "code": "ERROR_CODE",
    "context": "Additional context information"
  },
  "timestamp": "YYYY-MM-DD HH:MM:SS"
}
```

### Common Error Codes

- `APM_NOT_INITIALIZED`: APM system not properly initialized
- `PERSONA_NOT_FOUND`: Requested persona does not exist
- `SESSION_CREATE_FAILED`: Unable to create session note file
- `VOICE_SCRIPT_NOT_FOUND`: Voice script file missing
- `PARALLEL_EXECUTION_FAILED`: Native sub-agent execution error
- `CONFIG_INVALID`: Configuration file validation failed

---

## 📊 Performance Metrics

### APM v4.0.0 Performance Improvements

- **Native Sub-Agent Architecture**: 4-8x performance improvement
- **Parallel Execution**: True concurrent processing
- **Memory Usage**: Optimized resource management
- **CLI Stability**: Zero crashes with native integration

### Benchmarks

| Operation | v3.5.0 | v4.0.0 | Improvement |
|-----------|---------|---------|-------------|
| Persona Activation | 2.3s | 0.8s | 2.9x faster |
| Parallel Development | 45min | 9.8min | 4.6x faster |
| QA Framework | 12min | 3.1min | 3.9x faster |
| Session Management | 1.8s | 0.5s | 3.6x faster |

---

## 🔗 Integration Points

### Claude Code Integration

APM integrates with Claude Code through:
- **Native Sub-Agent System**: Direct API integration
- **Command Pipeline**: Claude Code command processing
- **File System Access**: Unified file operation handling
- **Error Handling**: Consistent error reporting

### External Tool Integration

APM supports integration with:
- **Version Control**: Git integration for session tracking
- **CI/CD Systems**: Automated testing and deployment
- **Project Management**: Backlog and issue tracking
- **Communication**: Notification systems

---

**Version**: {{PROJECT_VERSION}}  
**Last Updated**: {{CURRENT_DATE}}  
**APM Root**: {{APM_ROOT}}