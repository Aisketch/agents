# Master Plan Template - MECE Framework

**Purpose:** Comprehensive project planning template for Claude Flow autonomous execution with MECE (Mutually Exclusive, Collectively Exhaustive) structure.

**Important:** This is a documentation template. Create actual Master Plans as **JSON files** for execution.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [JSON Structure](#json-structure)
3. [MECE Principles](#mece-principles)
4. [Examples](#examples)
5. [Best Practices](#best-practices)
6. [Validation](#validation)
7. [Integration](#integration)

---

## 🎯 Overview

### What is a Master Plan?

A Master Plan is a structured JSON configuration that defines:
- **Multiple projects** to execute in parallel
- **Tasks** within each project with clear ownership
- **Agents** assigned to each task
- **Dependencies** and execution order
- **Autonomous settings** for unattended execution
- **Checkpointing** and recovery mechanisms

### When to Use

- ✅ Autonomous night runs (4-5 hours unattended)
- ✅ Multi-project coordination
- ✅ Complex workflows with dependencies
- ✅ Parallel execution across teams/domains
- ✅ Reproducible execution workflows

### File Format

**Template location:** `~/.claude/templates/project_management/master-plan.md` (this file)
**Actual plans:** Create as `.json` files (e.g., `night-work-plan.json`)

---

## 📊 JSON Structure

### Top-Level Schema

```json
{
  "planId": "unique-plan-identifier",
  "name": "Human-readable plan name",
  "version": "1.0.0",
  "created": "2025-11-02T20:00:00Z",
  "duration": "5 hours",
  "parallelProjects": 3,

  "projects": [...],
  "globalSettings": {...},
  "dependencies": [...],
  "checkpoints": {...},
  "notifications": {...}
}
```

### MECE Project Structure

```json
{
  "projects": [
    {
      "id": "project-1",
      "name": "Project Name",
      "path": "/absolute/path/to/project",
      "category": "documentation|development|research|analysis",
      "priority": "critical|high|medium|low",

      "tasks": [
        {
          "id": "task-1-1",
          "description": "Clear task description",
          "agents": ["agent-type-1", "agent-type-2"],
          "estimatedTime": "2h",
          "priority": "high",
          "dependencies": ["task-id"],
          "outputs": ["path/to/output.md"],
          "templates": [".claude/templates/category/template.md"],
          "mcp": ["required-mcp-server"],
          "validation": {
            "requiredSections": ["section1", "section2"],
            "maxFileSize": "10MB",
            "allowedFormats": [".md", ".js"]
          }
        }
      ],

      "resources": {
        "maxAgents": 5,
        "tokenBudget": 50000,
        "maxDuration": "3h"
      }
    }
  ]
}
```

### Global Settings

```json
{
  "globalSettings": {
    "autonomous": {
      "enabled": true,
      "maxDuration": "5h",
      "autoApprove": {
        "fileCreation": true,
        "fileEditing": true,
        "bashCommands": true,
        "agentSpawning": true,
        "memoryOperations": true,
        "gitOperations": false
      }
    },

    "execution": {
      "maxConcurrentAgents": 10,
      "maxConcurrentProjects": 3,
      "strategy": "parallel|sequential|adaptive",
      "errorHandling": "continue|pause|abort"
    },

    "safety": {
      "allowedDirectories": ["/path1/**", "/path2/**"],
      "forbiddenDirectories": ["/System/**"],
      "forbiddenCommands": ["rm -rf", "sudo"],
      "maxFilesCreated": 100,
      "maxFileSize": "10MB",
      "tokenLimit": 200000,
      "tokenWarningThreshold": 150000
    },

    "checkpoints": {
      "enabled": true,
      "interval": "30min",
      "autoSave": true,
      "maxCheckpoints": 10,
      "location": "/tmp/claude-flow-checkpoints"
    },

    "monitoring": {
      "progressTracking": true,
      "logLevel": "info|debug|error",
      "logFile": "/tmp/master-plan-execution.log",
      "metricsCollection": true
    },

    "recovery": {
      "autoRestart": true,
      "maxRestarts": 3,
      "restartDelay": "5min",
      "fallbackStrategy": "pause|skip|abort"
    },

    "notifications": {
      "enabled": true,
      "channels": ["webhook", "file"],
      "webhookUrl": "https://your-webhook.com/notify",
      "events": ["start", "milestone", "error", "completion"]
    }
  }
}
```

---

## 🎯 MECE Principles

### Mutually Exclusive (ME)

**Rule:** No overlap between categories

```json
// ✅ CORRECT: Clear separation
{
  "projects": [
    {
      "id": "docs-project",
      "category": "documentation",
      "tasks": [
        {"id": "write-guide", "type": "documentation"}
      ]
    },
    {
      "id": "code-project",
      "category": "development",
      "tasks": [
        {"id": "implement-api", "type": "development"}
      ]
    }
  ]
}

// ❌ WRONG: Overlap
{
  "projects": [
    {
      "id": "mixed-project",
      "tasks": [
        {"id": "write-and-code", "type": "documentation+development"}
        // Mixing concerns - not mutually exclusive!
      ]
    }
  ]
}
```

### Collectively Exhaustive (CE)

**Rule:** Cover all necessary work

```json
// ✅ CORRECT: Complete coverage
{
  "projects": [
    {
      "name": "Full Stack Development",
      "tasks": [
        {"id": "backend", "description": "API development"},
        {"id": "frontend", "description": "UI development"},
        {"id": "database", "description": "Schema design"},
        {"id": "tests", "description": "Testing"},
        {"id": "deployment", "description": "CI/CD setup"},
        {"id": "docs", "description": "Documentation"}
        // All aspects covered
      ]
    }
  ]
}

// ❌ WRONG: Missing critical parts
{
  "projects": [
    {
      "name": "Incomplete Development",
      "tasks": [
        {"id": "backend", "description": "API development"},
        {"id": "frontend", "description": "UI development"}
        // Missing: tests, deployment, docs!
      ]
    }
  ]
}
```

### MECE Categories for Claude Flow

**Standard categories (use these):**

```json
{
  "projectCategories": [
    "documentation",     // Writing docs, guides, tutorials
    "development",       // Code implementation
    "research",          // Investigation, analysis
    "testing",           // QA, validation
    "deployment",        // CI/CD, infrastructure
    "design",            // Architecture, UX/UI
    "optimization",      // Performance, refactoring
    "maintenance"        // Bug fixes, updates
  ],

  "taskTypes": [
    "creation",          // Creating new artifacts
    "modification",      // Updating existing
    "analysis",          // Investigation
    "validation",        // Checking, testing
    "coordination"       // Orchestration
  ],

  "priorities": [
    "critical",          // Must complete first
    "high",              // Important
    "medium",            // Normal
    "low"                // Nice to have
  ]
}
```

---

## 💻 Examples

### Example 1: Night Documentation Sprint

```json
{
  "planId": "night-docs-sprint-001",
  "name": "Claude Flow Wiki - Documentation Sprint",
  "version": "1.0.0",
  "duration": "5 hours",
  "parallelProjects": 2,

  "projects": [
    {
      "id": "wiki-docs",
      "name": "Claude Flow Wiki Documentation",
      "path": "/Users/God_Yurii/Downloads/AI_PROJECT/project_claude_code/claude_flow_wiki_2.11.25",
      "category": "documentation",
      "priority": "high",

      "tasks": [
        {
          "id": "swarm-guide",
          "description": "Create comprehensive swarm coordination guide",
          "agents": ["researcher", "technical-writer"],
          "estimatedTime": "2h",
          "priority": "critical",
          "outputs": ["docs/guides/swarm-coordination.md"],
          "templates": [".claude/templates/claude-flow/guides/step-by-step.md"],
          "mcp": ["claude-flow"],
          "validation": {
            "requiredSections": ["Overview", "Setup", "Examples", "Troubleshooting"],
            "minWords": 1500,
            "codeExamples": 3
          }
        },
        {
          "id": "mesh-topology-example",
          "description": "Create working example of mesh topology",
          "agents": ["coder", "code-analyzer"],
          "estimatedTime": "1.5h",
          "priority": "high",
          "dependencies": ["swarm-guide"],
          "outputs": ["examples/mesh-topology/implementation.js", "examples/mesh-topology/README.md"],
          "templates": [".claude/templates/claude-flow/examples/code-example.md"],
          "mcp": ["claude-flow", "github"]
        },
        {
          "id": "troubleshooting-guide",
          "description": "Common issues and solutions guide",
          "agents": ["analyst", "technical-writer"],
          "estimatedTime": "1h",
          "priority": "medium",
          "outputs": ["docs/troubleshooting.md"],
          "templates": [".claude/templates/claude-flow/troubleshooting/common-issues.md"]
        }
      ],

      "resources": {
        "maxAgents": 6,
        "tokenBudget": 80000,
        "maxDuration": "4h"
      }
    },

    {
      "id": "api-reference",
      "name": "API Reference Documentation",
      "path": "/Users/God_Yurii/Downloads/AI_PROJECT/project_claude_code/claude_flow_wiki_2.11.25",
      "category": "documentation",
      "priority": "medium",

      "tasks": [
        {
          "id": "mcp-tools-reference",
          "description": "Document all MCP tools with examples",
          "agents": ["api-docs", "coder"],
          "estimatedTime": "2h",
          "priority": "high",
          "outputs": ["docs/api/mcp-tools.md"],
          "templates": [".claude/templates/documentation/api-reference.md"],
          "mcp": ["claude-flow"]
        }
      ],

      "resources": {
        "maxAgents": 2,
        "tokenBudget": 40000,
        "maxDuration": "2h"
      }
    }
  ],

  "globalSettings": {
    "autonomous": {
      "enabled": true,
      "maxDuration": "5h",
      "autoApprove": {
        "fileCreation": true,
        "fileEditing": true,
        "bashCommands": true,
        "agentSpawning": true,
        "memoryOperations": true,
        "gitOperations": false
      }
    },
    "execution": {
      "maxConcurrentAgents": 8,
      "maxConcurrentProjects": 2,
      "strategy": "parallel",
      "errorHandling": "continue"
    },
    "checkpoints": {
      "enabled": true,
      "interval": "30min",
      "autoSave": true
    },
    "notifications": {
      "enabled": true,
      "events": ["start", "25%", "50%", "75%", "completion", "error"]
    }
  }
}
```

### Example 2: Multi-Project Development

```json
{
  "planId": "multi-dev-001",
  "name": "Parallel Development Sprint",
  "duration": "4 hours",
  "parallelProjects": 3,

  "projects": [
    {
      "id": "backend-api",
      "name": "Backend API Development",
      "path": "/path/to/backend",
      "category": "development",
      "tasks": [
        {
          "id": "rest-endpoints",
          "description": "Implement REST API endpoints",
          "agents": ["backend-dev", "tester"],
          "estimatedTime": "3h",
          "outputs": ["src/api/routes.js", "tests/api.test.js"]
        }
      ]
    },
    {
      "id": "frontend-ui",
      "name": "Frontend Development",
      "path": "/path/to/frontend",
      "category": "development",
      "tasks": [
        {
          "id": "components",
          "description": "Build React components",
          "agents": ["coder", "reviewer"],
          "estimatedTime": "3h",
          "outputs": ["src/components/**/*.jsx"]
        }
      ]
    },
    {
      "id": "research-market",
      "name": "Market Research",
      "path": "/path/to/research",
      "category": "research",
      "tasks": [
        {
          "id": "competitor-analysis",
          "description": "Analyze top 5 competitors",
          "agents": ["researcher", "analyst"],
          "estimatedTime": "2h",
          "outputs": ["research/competitors.md"]
        }
      ]
    }
  ],

  "globalSettings": {
    "execution": {
      "maxConcurrentProjects": 3,
      "strategy": "parallel"
    }
  }
}
```

---

## 🎯 Best Practices

### 1. Planning Phase

**Before creating Master Plan:**

```bash
# Questions to answer:
1. What are the distinct project categories? (MECE)
2. What tasks are truly independent? (Parallelization)
3. What are the dependencies? (Execution order)
4. What outputs are expected? (Validation)
5. What can go wrong? (Error handling)
```

### 2. MECE Verification

**Checklist:**

```
✅ Each project has single clear category
✅ No task belongs to multiple categories
✅ All necessary work is covered
✅ No duplicate work across projects
✅ Dependencies are clearly defined
✅ Outputs don't overlap
```

### 3. Estimation

**Time estimation formula:**

```
Estimated Time = (Base Time × Complexity Factor) + Buffer

Complexity Factors:
- Simple documentation: 1.0x
- Code implementation: 1.5x
- Research/analysis: 2.0x
- Complex integration: 2.5x

Buffer: 20% for unexpected issues
```

### 4. Token Budget

**Token estimation:**

```json
{
  "tokenEstimation": {
    "documentation": "~10,000 tokens/hour",
    "codeGeneration": "~15,000 tokens/hour",
    "research": "~20,000 tokens/hour",
    "analysis": "~12,000 tokens/hour"
  },

  "example": {
    "task": "2h documentation task",
    "estimated": "2h × 10,000 = 20,000 tokens",
    "withBuffer": "20,000 × 1.2 = 24,000 tokens"
  }
}
```

### 5. Priority Matrix

```
Critical: Must complete for project success
High:     Important, complete if possible
Medium:   Desired, skip if time runs out
Low:      Nice to have, lowest priority
```

### 6. Safety Rules

```json
{
  "always": [
    "Define allowed directories explicitly",
    "Use checkpoints every 30 minutes",
    "Set token warning thresholds",
    "Configure error recovery",
    "Enable progress tracking"
  ],

  "never": [
    "Allow unlimited file creation",
    "Skip validation checks",
    "Disable safety limits",
    "Use production credentials",
    "Allow destructive commands"
  ]
}
```

---

## ✅ Validation

### Pre-Execution Validation

```bash
#!/bin/bash
# validate-master-plan.sh

PLAN_FILE="$1"

echo "🔍 Validating Master Plan..."

# 1. JSON syntax
if ! jq empty "$PLAN_FILE" 2>/dev/null; then
    echo "❌ Invalid JSON syntax"
    exit 1
fi

# 2. Required fields
REQUIRED_FIELDS=(
    ".planId"
    ".name"
    ".projects"
    ".globalSettings"
)

for field in "${REQUIRED_FIELDS[@]}"; do
    if ! jq -e "$field" "$PLAN_FILE" >/dev/null; then
        echo "❌ Missing required field: $field"
        exit 1
    fi
done

# 3. MECE verification
# Check for duplicate task IDs
DUPLICATES=$(jq -r '[.projects[].tasks[].id] | group_by(.) | map(select(length > 1)) | .[][]' "$PLAN_FILE")
if [ -n "$DUPLICATES" ]; then
    echo "❌ Duplicate task IDs found: $DUPLICATES"
    exit 1
fi

# 4. Path validation
while read -r path; do
    if [ ! -d "$path" ]; then
        echo "⚠️  Warning: Path not found: $path"
    fi
done < <(jq -r '.projects[].path' "$PLAN_FILE")

# 5. Time budget
TOTAL_TIME=$(jq '[.projects[].tasks[].estimatedTime |
    gsub("h"; "") | tonumber] | add' "$PLAN_FILE")
MAX_DURATION=$(jq -r '.globalSettings.autonomous.maxDuration |
    gsub("h"; "") | tonumber' "$PLAN_FILE")

if [ "$TOTAL_TIME" -gt "$MAX_DURATION" ]; then
    echo "⚠️  Warning: Total estimated time ($TOTAL_TIME h) exceeds max duration ($MAX_DURATION h)"
fi

echo "✅ Master Plan validation passed"
```

### Runtime Validation

```javascript
// During execution, validate:
- Output files are created
- Required sections are present
- Token budget not exceeded
- Time limits respected
- Dependencies satisfied
```

---

## 🔗 Integration

### With Claude Flow

```bash
# Execute Master Plan with Claude Flow
npx claude-flow execute-plan \
  --plan /tmp/master-plan.json \
  --autonomous \
  --settings .claude/settings-autonomous.json \
  --log /tmp/execution.log
```

### With Hooks

```bash
# .claude/hooks/pre-execution.sh
#!/bin/bash

PLAN_FILE="$1"

# Validate plan
bash validate-master-plan.sh "$PLAN_FILE"

# Load into memory
npx claude-flow memory store \
  --key "execution/master-plan" \
  --file "$PLAN_FILE"

# Set execution context
npx claude-flow memory store \
  --key "execution/start-time" \
  --value "$(date +%s)"
```

### With Autonomous Runner

```bash
#!/bin/bash
# autonomous-runner.sh

PLAN_FILE="$1"

# Pre-flight checks
validate-master-plan.sh "$PLAN_FILE"

# Execute
npx claude-flow execute-plan \
  --plan "$PLAN_FILE" \
  --autonomous \
  --checkpoint-interval 30m \
  --max-duration 5h \
  --monitor

# Post-execution report
npx claude-flow generate-report \
  --plan "$PLAN_FILE" \
  --output /tmp/execution-report.md
```

---

## 📚 Additional Resources

### Related Templates

- `.claude/templates/base/base-template.md` - Base template structure
- `.claude/templates/responses/short-answer.md` - Quick response format
- `.claude/templates/claude-flow/guides/step-by-step.md` - Tutorial format

### Documentation

- Claude Flow docs: https://github.com/ruvnet/claude-flow
- Claude Code docs: https://docs.claude.com/claude-code
- MECE framework: McKinsey problem-solving methodology

### Tools

- `validate-master-plan.sh` - Plan validation script
- `autonomous-runner.sh` - Autonomous execution script
- `generate-report.sh` - Post-execution report generator

---

## 🎯 Quick Start

### 1. Copy this template

```bash
cp ~/.claude/templates/project_management/master-plan.md \
   /tmp/my-plan-draft.md
```

### 2. Convert to JSON

```bash
# Create JSON from template structure
cat > /tmp/my-master-plan.json <<'EOF'
{
  "planId": "my-plan-001",
  "name": "My Project",
  // ... rest of structure
}
EOF
```

### 3. Validate

```bash
validate-master-plan.sh /tmp/my-master-plan.json
```

### 4. Execute

```bash
npx claude-flow execute-plan --plan /tmp/my-master-plan.json
```

---

**Version:** 1.0.0
**Last Updated:** 2025-11-02
**Maintainer:** Claude Flow Wiki Project
**License:** Use freely for Claude Flow projects
