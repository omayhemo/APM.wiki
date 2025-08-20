# Debugging Agents

This guide covers monitoring, troubleshooting, and debugging techniques for Coherence APM Framework v4.2.0 agent behavior and performance.

## Overview

Coherence APM's debugging capabilities provide:
- **Session Management and Monitoring** with comprehensive logging and archival
- **Voice Notification System** debugging and TTS troubleshooting
- **Command Execution Tracing** for workflow analysis and optimization
- **Persona Behavior Analysis** with workspace boundary enforcement
- **Performance Monitoring** for parallel execution and resource usage
- **Integration Debugging** with external tools and services

## Debugging Architecture

### Core Monitoring Components

```mermaid
graph TB
    subgraph "Session Layer"
        A[Session Notes]
        B[Voice Logs]
        C[Command History]
        D[Context Tracking]
    end
    
    subgraph "Execution Layer"
        E[Persona Activation]
        F[Command Processing]
        G[Parallel Coordination]
        H[Result Integration]
    end
    
    subgraph "System Layer"
        I[TTS System]
        J[File Operations]
        K[Resource Usage]
        L[Error Handling]
    end
    
    subgraph "Integration Layer"
        M[Git Integration]
        N[External Tools]
        O[Workspace Monitoring]
        P[Performance Tracking]
    end
    
    A --> E
    B --> I
    C --> F
    D --> G
    
    E --> I
    F --> J
    G --> K
    H --> L
    
    I --> M
    J --> N
    K --> O
    L --> P
```

## Session Debugging

### Session Note Analysis

Coherence APM maintains comprehensive session logs for debugging and analysis:

```bash
# View current session notes directory
ls -la /path/to/coherence/.apm/session_notes/

# Analyze session patterns
grep "ERROR\|WARN\|FAIL" /path/to/coherence/.apm/session_notes/*.md

# Check session timing and performance
grep "Duration\|Time\|Performance" /path/to/coherence/.apm/session_notes/*.md
```

### Session Note Structure

Each session note contains structured debugging information:

```markdown
# Session: 2025-01-15-14-30-45-Coherence-Analysis

## Session Metadata
- **Start Time**: 2025-01-15 14:30:45
- **Active Persona**: Analyst
- **Project Context**: /project/development
- **User**: developer@company.com

## Execution Trace
1. **14:30:45** - Coherence Orchestrator activated
2. **14:30:46** - Loading AP Mapping knowledge base
3. **14:30:47** - Analyst persona activated
4. **14:30:48** - Workspace boundaries verified
5. **14:30:50** - Analysis command executed

## Performance Metrics
- **Command Response Time**: 2.3 seconds
- **Memory Usage**: 156 MB
- **File Operations**: 23 reads, 5 writes
- **API Calls**: 0

## Errors and Warnings
- **WARNING**: Slow file system response on large repository
- **INFO**: Voice notification system operational

## Resource Usage
- **CPU**: 15% average, 45% peak
- **Memory**: 156 MB / 8 GB available
- **Disk I/O**: 2.1 MB read, 456 KB written
- **Network**: 0 KB (offline operation)
```

### Debug Session Commands

Enable detailed debugging for troubleshooting:

```bash
# Enable comprehensive debugging
export COHERENCE_DEBUG=true
export COHERENCE_LOG_LEVEL=DEBUG
export COHERENCE_TRACE=true

# Run with debug output
/coherence --debug --verbose

# Capture detailed logs
/analyst --debug 2>&1 | tee debug_session.log
```

## Voice System Debugging

### TTS System Monitoring

The Text-to-Speech system includes comprehensive debugging capabilities:

```bash
# Test TTS system
bash /path/to/coherence/.apm/agents/scripts/test-tts-installation.sh

# Debug specific TTS provider
bash /path/to/coherence/.apm/agents/scripts/tts-providers/piper.sh --debug

# Check TTS configuration
cat /path/to/coherence/.apm/config/tts-config.json

# Monitor TTS logs
tail -f /path/to/coherence/.apm/logs/tts.log
```

### Voice Script Debugging

Debug individual voice scripts for persona notifications:

```bash
# Test persona voice script
bash /path/to/coherence/.apm/agents/voice/speakAnalyst.sh "Test message" --debug

# Check voice script permissions
ls -la /path/to/coherence/.apm/agents/voice/

# Validate voice script syntax
bash -n /path/to/coherence/.apm/agents/voice/speakAnalyst.sh

# Monitor voice notifications
grep "Voice" /path/to/coherence/.apm/session_notes/*.md
```

### Common TTS Issues

| Issue | Symptoms | Diagnosis | Solution |
|-------|----------|-----------|----------|
| No audio output | Silent notifications | Check system audio | Configure TTS provider |
| Permission denied | Script execution fails | Check file permissions | `chmod +x voice/*.sh` |
| Provider not found | TTS system error | Check provider installation | Install/configure TTS provider |
| Slow audio response | Delayed notifications | Check TTS performance | Optimize TTS settings |

## Command Execution Debugging

### Command Tracing

Monitor command execution with detailed tracing:

```bash
# Enable command tracing
export COHERENCE_TRACE_COMMANDS=true

# Trace specific command
/parallel-architecture --trace

# Analyze command performance
grep "COMMAND\|EXEC\|DURATION" debug_session.log
```

### Parallel Command Debugging

Debug parallel execution and coordination:

```bash
# Monitor parallel command execution
/parallel-sprint --debug --monitor

# Check parallel coordination logs
grep "PARALLEL\|COORD\|SYNC" /path/to/coherence/.apm/logs/parallel.log

# Analyze resource allocation
ps aux | grep coherence
top -p $(pgrep -d, coherence)
```

### Command Performance Analysis

```bash
# Performance benchmarking script
#!/bin/bash

echo "=== Command Performance Analysis ==="

# Test individual commands
for cmd in analyst architect developer qa; do
    echo "Testing /$cmd..."
    start_time=$(date +%s.%N)
    
    # Execute command with timeout
    timeout 300 /$cmd --quick-test
    
    end_time=$(date +%s.%N)
    duration=$(echo "$end_time - $start_time" | bc)
    
    echo "  Duration: ${duration}s"
    echo "  Memory: $(ps -o rss= -p $$ | awk '{print $1/1024 " MB"}')"
    echo ""
done

# Test parallel commands
echo "Testing parallel execution..."
start_time=$(date +%s.%N)

/parallel-architecture --benchmark

end_time=$(date +%s.%N)
duration=$(echo "$end_time - $start_time" | bc)

echo "  Parallel Duration: ${duration}s"
```

## Persona Behavior Debugging

### Workspace Boundary Monitoring

Monitor and debug workspace boundary enforcement:

```bash
# Check workspace boundaries
grep "WORKSPACE\|BOUNDARY\|FORBIDDEN" /path/to/coherence/.apm/logs/personas.log

# Monitor file access patterns
strace -e trace=file -o file_access.log /analyst

# Analyze workspace violations
grep "Permission denied\|Access denied" file_access.log
```

### Persona State Analysis

Debug persona activation and state management:

```bash
# Check active persona state
echo $COHERENCE_ACTIVE_PERSONA

# Monitor persona transitions
grep "ACTIVATE\|DEACTIVATE\|TRANSITION" /path/to/coherence/.apm/session_notes/*.md

# Analyze persona behavior patterns
awk '/PERSONA/ {print $0}' /path/to/coherence/.apm/logs/session.log
```

### Communication Standards Debugging

Verify adherence to communication protocols:

```bash
# Check communication standards compliance
grep "COMMUNICATION\|PROTOCOL\|PHASE" debug_session.log

# Validate phase summaries
grep "PHASE SUMMARY" /path/to/coherence/.apm/session_notes/*.md

# Monitor audio notifications
grep "Audio\|Voice\|TTS" /path/to/coherence/.apm/logs/voice.log
```

## Performance Monitoring

### System Resource Monitoring

Monitor Coherence APM resource usage in real-time:

```bash
# Real-time monitoring script
#!/bin/bash

echo "=== Coherence APM Performance Monitor ==="

while true; do
    echo "$(date): Performance Snapshot"
    
    # CPU usage
    cpu_usage=$(ps -o %cpu= -p $(pgrep -f coherence) | awk '{sum+=$1} END {print sum}')
    echo "  CPU Usage: ${cpu_usage}%"
    
    # Memory usage
    mem_usage=$(ps -o rss= -p $(pgrep -f coherence) | awk '{sum+=$1} END {print sum/1024}')
    echo "  Memory Usage: ${mem_usage} MB"
    
    # File descriptors
    fd_count=$(lsof -p $(pgrep -f coherence) | wc -l)
    echo "  Open Files: ${fd_count}"
    
    # Session count
    session_count=$(ls /path/to/coherence/.apm/session_notes/ | wc -l)
    echo "  Active Sessions: ${session_count}"
    
    echo ""
    sleep 5
done
```

### Parallel Execution Monitoring

Monitor parallel command performance and coordination:

```bash
# Parallel execution analyzer
#!/bin/bash

echo "=== Parallel Execution Analysis ==="

# Monitor parallel processes
pstree -p $(pgrep -f coherence)

# Check coordination timing
grep "PARALLEL\|SYNC\|COORDINATE" /path/to/coherence/.apm/logs/parallel.log | tail -20

# Analyze resource contention
iostat -x 1 10 | grep -E "(Device|coherence)"

# Monitor network usage (if applicable)
netstat -i | grep -v "^lo"
```

### Session Performance Analysis

```bash
# Session performance analyzer
#!/bin/bash

SESSIONS_DIR="/path/to/coherence/.apm/session_notes"

echo "=== Session Performance Analysis ==="

# Calculate session durations
for session in "$SESSIONS_DIR"/*.md; do
    if [ -f "$session" ]; then
        start_time=$(grep "Start Time" "$session" | head -1 | awk '{print $3" "$4}')
        end_time=$(grep "End Time" "$session" | head -1 | awk '{print $3" "$4}')
        
        if [ -n "$start_time" ] && [ -n "$end_time" ]; then
            duration=$(date -d "$end_time" +%s) - $(date -d "$start_time" +%s)
            echo "$(basename "$session"): ${duration}s"
        fi
    fi
done

# Analyze command frequency
echo ""
echo "=== Command Usage Frequency ==="
grep -h "Command:" "$SESSIONS_DIR"/*.md | sort | uniq -c | sort -nr
```

## Integration Debugging

### Git Integration Monitoring

Debug Git integration and version control operations:

```bash
# Monitor Git operations
export GIT_TRACE=1
export GIT_TRACE_PERFORMANCE=1
export GIT_TRACE_SETUP=1

# Run Coherence with Git tracing
/coherence --git-debug

# Analyze Git performance
grep "git" /path/to/coherence/.apm/logs/integration.log
```

### External Tool Integration

Debug integration with external development tools:

```bash
# Check tool availability
which code vim emacs git docker kubectl

# Test tool integrations
/coherence --test-integrations

# Monitor tool invocations
strace -e trace=execve -o tool_calls.log /coherence

# Analyze tool performance
grep "TOOL\|EXTERNAL\|INTEGRATION" debug_session.log
```

### API and Service Integration

Monitor external API calls and service integrations:

```bash
# Network monitoring for API calls
tcpdump -i any -w api_traffic.pcap "host api.service.com"

# HTTP request logging
export COHERENCE_HTTP_DEBUG=true

# Service health checks
curl -s -o /dev/null -w "%{http_code} %{time_total}s" https://api.service.com/health
```

## Troubleshooting Common Issues

### Session Management Issues

| Issue | Symptoms | Diagnosis | Solution |
|-------|----------|-----------|----------|
| Session not created | No session notes | Check permissions | Fix directory permissions |
| Session notes empty | Empty session files | Check write access | Verify file system |
| Session cleanup fails | Old sessions remain | Check cleanup scripts | Run manual cleanup |
| Context loss | Missing session context | Check session persistence | Restart Coherence |

### Voice System Issues

| Issue | Symptoms | Diagnosis | Solution |
|-------|----------|-----------|----------|
| No audio | Silent notifications | Test TTS system | Configure audio output |
| Wrong voice | Incorrect persona voice | Check voice scripts | Update voice configuration |
| Audio delay | Slow notifications | Monitor TTS performance | Optimize TTS settings |
| Audio quality poor | Distorted sound | Check audio drivers | Update audio system |

### Performance Issues

| Issue | Symptoms | Diagnosis | Solution |
|-------|----------|-----------|----------|
| Slow commands | High response time | Monitor resource usage | Optimize configuration |
| Memory leaks | Increasing memory usage | Check for memory leaks | Restart services |
| High CPU usage | System slowdown | Identify CPU-intensive operations | Optimize algorithms |
| Disk I/O issues | Slow file operations | Monitor disk performance | Use faster storage |

### Integration Issues

| Issue | Symptoms | Diagnosis | Solution |
|-------|----------|-----------|----------|
| Git errors | Version control failures | Check Git configuration | Fix Git setup |
| Tool not found | External tool errors | Verify tool installation | Install missing tools |
| API timeouts | Service integration failures | Check network connectivity | Configure timeouts |
| Permission denied | Access control errors | Verify permissions | Fix access controls |

## Advanced Debugging Techniques

### Log Analysis and Correlation

```bash
# Comprehensive log analysis
#!/bin/bash

LOGS_DIR="/path/to/coherence/.apm/logs"

echo "=== Comprehensive Log Analysis ==="

# Error correlation
echo "Error Patterns:"
grep -h "ERROR\|FATAL" "$LOGS_DIR"/*.log | sort | uniq -c | sort -nr

# Warning trends
echo "Warning Trends:"
grep -h "WARN" "$LOGS_DIR"/*.log | awk '{print $1" "$2}' | sort | uniq -c

# Performance patterns
echo "Performance Issues:"
grep -h "SLOW\|TIMEOUT\|LATENCY" "$LOGS_DIR"/*.log | tail -10

# Integration failures
echo "Integration Failures:"
grep -h "INTEGRATION\|API\|EXTERNAL" "$LOGS_DIR"/*.log | grep -i "fail\|error" | tail -5
```

### Debug Mode Configuration

Enable comprehensive debugging across all components:

```bash
# Enable full debug mode
export COHERENCE_DEBUG=true
export COHERENCE_LOG_LEVEL=DEBUG
export COHERENCE_TRACE=true
export COHERENCE_PROFILE=true
export COHERENCE_MONITOR=true

# Persona-specific debugging
export ANALYST_DEBUG=true
export ARCHITECT_DEBUG=true
export DEVELOPER_DEBUG=true
export QA_DEBUG=true

# System-level debugging
export TTS_DEBUG=true
export SESSION_DEBUG=true
export PARALLEL_DEBUG=true
export INTEGRATION_DEBUG=true
```

### Performance Profiling

```bash
# CPU profiling
perf record -g /path/to/coherence/coherence-orchestrator
perf report --stdio > cpu_profile.txt

# Memory profiling
valgrind --tool=massif /path/to/coherence/coherence-orchestrator
ms_print massif.out.* > memory_profile.txt

# I/O profiling
iotop -a -o -d 1 -n 60 > io_profile.txt &
/coherence --profile-io
```

## Monitoring and Alerting

### Health Check Scripts

```bash
# Coherence health check
#!/bin/bash

echo "=== Coherence APM Health Check ==="

# Check core services
services=("coherence-orchestrator" "tts-manager" "session-manager")
for service in "${services[@]}"; do
    if pgrep -f "$service" > /dev/null; then
        echo "✓ $service: Running"
    else
        echo "✗ $service: Stopped"
    fi
done

# Check disk space
available_space=$(df -h /path/to/coherence | awk 'NR==2 {print $4}')
echo "Available disk space: $available_space"

# Check memory usage
memory_usage=$(free -h | grep Mem | awk '{print $3"/"$2}')
echo "Memory usage: $memory_usage"

# Test basic functionality
if /coherence --health-check > /dev/null 2>&1; then
    echo "✓ Basic functionality: OK"
else
    echo "✗ Basic functionality: Failed"
fi
```

### Automated Monitoring

```bash
# Continuous monitoring script
#!/bin/bash

MONITOR_INTERVAL=60
ALERT_THRESHOLD_CPU=80
ALERT_THRESHOLD_MEM=85

while true; do
    # Check CPU usage
    cpu_usage=$(ps -o %cpu= -p $(pgrep -f coherence) | awk '{sum+=$1} END {print sum}')
    if (( $(echo "$cpu_usage > $ALERT_THRESHOLD_CPU" | bc -l) )); then
        echo "ALERT: High CPU usage: ${cpu_usage}%"
    fi
    
    # Check memory usage
    mem_percent=$(ps -o %mem= -p $(pgrep -f coherence) | awk '{sum+=$1} END {print sum}')
    if (( $(echo "$mem_percent > $ALERT_THRESHOLD_MEM" | bc -l) )); then
        echo "ALERT: High memory usage: ${mem_percent}%"
    fi
    
    # Check session errors
    error_count=$(grep -c "ERROR" /path/to/coherence/.apm/logs/*.log 2>/dev/null || echo 0)
    if [ "$error_count" -gt 10 ]; then
        echo "ALERT: High error rate: $error_count errors"
    fi
    
    sleep $MONITOR_INTERVAL
done
```

---

**Next Steps**: Review [Performance Optimization](performance-optimization.md) for system tuning and [Integration Patterns](integration-patterns.md) for external tool debugging.