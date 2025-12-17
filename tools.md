# Qwen Code Built-in Tools Documentation

Comprehensive documentation of Qwen Code's built-in tools and capabilities.

## Table of Contents

- [Overview](#overview)
- [Core Tools](#core-tools)
- [Code Understanding Tools](#code-understanding-tools)
- [Vision Tools](#vision-tools)
- [Workflow Automation Tools](#workflow-automation-tools)
- [Session Management Tools](#session-management-tools)
- [Parser and Analysis Tools](#parser-and-analysis-tools)
- [Tool Usage Patterns](#tool-usage-patterns)
- [Advanced Tool Features](#advanced-tool-features)

## Overview

Qwen Code includes a powerful set of built-in tools designed specifically for code understanding, editing, and workflow automation. These tools are automatically available in all Qwen Code sessions and can be invoked through natural language prompts.

### Tool Categories

1. **Code Understanding** - Enhanced parsing and analysis
2. **Vision** - Image and diagram analysis
3. **Workflow Automation** - Git and operational tasks
4. **Session Management** - Persistence and compression
5. **Parser Tools** - Deep code analysis

## Core Tools

### 1. Enhanced Code Parser

**Purpose**: Parse and understand code with deep context awareness

**Capabilities**:
- Multi-language support (JavaScript, Python, Java, Go, etc.)
- Cross-file dependency tracking
- AST (Abstract Syntax Tree) analysis
- Pattern recognition

**Usage**:
```bash
qwen "Use your enhanced parser to analyze this codebase structure" -o text

qwen "Parse all JavaScript files and identify architectural patterns" -o text
```

**Output**:
```json
{
  "files_analyzed": 45,
  "languages": ["javascript", "typescript", "python"],
  "patterns": ["MVC", "Factory", "Observer"],
  "dependencies": {...},
  "complexity_score": 7.2
}
```

### 2. File System Navigator

**Purpose**: Navigate and explore codebase structure intelligently

**Capabilities**:
- Directory tree generation
- File type classification
- Size and complexity metrics
- Dependency mapping

**Usage**:
```bash
qwen "Navigate the project structure and create a comprehensive map" -o text

qwen "Find all configuration files and explain their purpose" -o text
```

**Features**:
- Automatic file discovery
- Relevance scoring
- Context-aware exploration

### 3. Code Search and Index

**Purpose**: Intelligent code search across entire codebase

**Capabilities**:
- Semantic search (not just text)
- Function and class location
- Usage tracking
- Reference resolution

**Usage**:
```bash
qwen "Find all functions that handle user authentication" -o text

qwen "Search for SQL injection vulnerabilities in this codebase" -o text
```

## Code Understanding Tools

### 1. Dependency Analyzer

**Purpose**: Analyze and visualize code dependencies

**Capabilities**:
- Build dependency graphs
- Identify circular dependencies
- Detect unused dependencies
- Version compatibility checks

**Usage**:
```bash
qwen "Analyze dependencies and create a dependency graph" -o text

qwen "Identify circular dependencies in this module" -o text

qwen "Find unused dependencies that can be removed" -o text
```

**Example Output**:
```
Dependency Graph:
auth/
  ├─ depends on: user (user.js)
  ├─ depends on: crypto (built-in)
  └─ depends on: db (database.js)

Circular Dependencies Detected:
- user.js → auth.js → user.js
```

### 2. Code Metrics Calculator

**Purpose**: Calculate code quality and complexity metrics

**Capabilities**:
- Cyclomatic complexity
- Lines of code (LOC)
- Function length analysis
- Coupling and cohesion metrics
- Maintainability index

**Usage**:
```bash
qwen "Calculate code metrics for this project" -o text

qwen "Identify functions with high complexity that need refactoring" -o text
```

**Metrics Provided**:
```json
{
  "total_loc": 15420,
  "average_function_length": 23,
  "cyclomatic_complexity": {
    "average": 4.2,
    "high_complexity": ["auth.js:45", "db.js:67"]
  },
  "maintainability_index": 72,
  "technical_debt_ratio": "15%"
}
```

### 3. Pattern Detector

**Purpose**: Identify design patterns and anti-patterns

**Capabilities**:
- Design pattern recognition (GoF patterns)
- Architectural pattern detection
- Anti-pattern identification
- Code smell detection

**Usage**:
```bash
qwen "Identify design patterns used in this codebase" -o text

qwen "Find code smells and anti-patterns" -o text
```

**Patterns Detected**:
```
Design Patterns:
- Singleton: config.js, logger.js
- Factory: component-factory.js
- Observer: event-system.js

Anti-patterns:
- God Object: main.js (too many responsibilities)
- Callback Hell: async-operations.js
- Magic Numbers: calculations.js
```

### 4. Data Flow Analyzer

**Purpose**: Trace data flow through the application

**Capabilities**:
- Input/output tracking
- Data transformation mapping
- Side effect identification
- Immutable data detection

**Usage**:
```bash
qwen "Trace data flow through the authentication process" -o text

qwen "Identify all data mutations in this module" -o text
```

### 5. Security Vulnerability Scanner

**Purpose**: Scan for security issues

**Capabilities**:
- OWASP Top 10 detection
- SQL injection scanning
- XSS vulnerability detection
- Authentication flaw detection
- Cryptographic issue identification

**Usage**:
```bash
qwen "Scan for security vulnerabilities" -o text

qwen "Check for OWASP Top 10 compliance" -o text

qwen "Identify potential SQL injection points" -o text
```

**Vulnerability Report**:
```json
{
  "total_issues": 12,
  "critical": 2,
  "high": 3,
  "medium": 5,
  "low": 2,
  "issues": [
    {
      "type": "SQL Injection",
      "file": "user-query.js",
      "line": 45,
      "severity": "Critical",
      "description": "User input not sanitized"
    }
  ]
}
```

## Vision Tools

### 1. Automatic Image Detection

**Purpose**: Automatically detect and analyze images in context

**Capabilities**:
- Automatic model switching to vision-capable variants
- Image format support (PNG, JPG, SVG, etc.)
- Diagram recognition
- Screenshot analysis

**Usage**:
```bash
qwen "Analyze this architecture diagram" -o text

qwen "Review this UI mockup" -o text
```

**No Special Flags Required**: Qwen automatically detects images and switches to vision models.

### 2. Architecture Diagram Analyzer

**Purpose**: Analyze system architecture diagrams

**Capabilities**:
- Component identification
- Data flow interpretation
- Technology stack inference
- Scalability assessment
- Bottleneck identification

**Usage**:
```bash
qwen "Analyze this architecture diagram and identify components" -o text

qwen "Assess scalability of this system design" -o text

qwen "Identify potential bottlenecks in this architecture" -o text
```

**Analysis Output**:
```markdown
## Architecture Analysis

### Components
1. **Frontend** (React)
   - State Management: Redux
   - HTTP Client: Axios

2. **API Gateway** (Kong)
   - Rate Limiting
   - Authentication

3. **Microservices**
   - User Service (Node.js)
   - Order Service (Java)
   - Payment Service (Python)

### Data Flow
1. User → Frontend → API Gateway
2. API Gateway → Auth Service
3. API Gateway → Microservices
4. Microservices → Database

### Identified Issues
- Single point of failure: API Gateway
- No circuit breaker pattern
- Database bottleneck potential
```

### 3. UI/UX Reviewer

**Purpose**: Analyze UI mockups and screenshots

**Capabilities**:
- Visual hierarchy assessment
- Usability issue detection
- Accessibility compliance check
- Responsive design analysis
- Brand consistency review

**Usage**:
```bash
qwen "Review this UI mockup for usability issues" -o text

qwen "Check accessibility compliance of this design" -o text

qwen "Assess mobile responsiveness of this layout" -o text
```

### 4. Error Screenshot Analyzer

**Purpose**: Analyze error screenshots and logs

**Capabilities**:
- Error type identification
- Stack trace interpretation
- Root cause analysis
- Solution recommendations
- Similar error patterns

**Usage**:
```bash
qwen "Analyze this error screenshot and identify the issue" -o text

qwen "Debug this error and suggest fixes" -o text
```

## Workflow Automation Tools

### 1. Git Operation Handler

**Purpose**: Automate Git workflows and operations

**Capabilities**:
- Branch management
- Merge conflict resolution
- Commit message generation
- Pull request preparation
- Rebase assistance

**Usage**:
```bash
qwen "Handle this merge conflict" -o text

qwen "Create a feature branch and prepare for PR" -o text

qwen "Generate proper commit messages for these changes" -o text
```

### 2. Pull Request Assistant

**Purpose**: Help create and manage pull requests

**Capabilities**:
- Change description generation
- Review checklist creation
- Risk assessment
- Test coverage reports
- Documentation updates

**Usage**:
```bash
qwen "Prepare a pull request for these changes" -o text

qwen "Create a review checklist for this PR" -o text

qwen "Generate PR description with risk assessment" -o text
```

### 3. CI/CD Pipeline Analyzer

**Purpose**: Analyze and optimize CI/CD workflows

**Capabilities**:
- Pipeline visualization
- Bottleneck identification
- Optimization suggestions
- Test coverage analysis
- Deployment strategy review

**Usage**:
```bash
qwen "Analyze this CI/CD pipeline and suggest improvements" -o text

qwen "Optimize test execution time" -o text
```

## Session Management Tools

### 1. Conversation Compression

**Purpose**: Manage long conversations efficiently

**Capabilities**:
- Automatic summarization
- Token limit management
- Context preservation
- Key insight extraction

**Usage**:
```bash
qwen -c 4000 "Long analysis task" -o text
```

**How It Works**:
- Monitors token count
- Summarizes when threshold reached
- Preserves critical context
- Maintains conversation flow

### 2. Session Persistence

**Purpose**: Save and resume conversations

**Capabilities**:
- Session listing
- Session resumption
- Session export
- Context restoration

**Usage**:
```bash
qwen --list-sessions
qwen -r 0 "Continue analysis"
qwen -r 0 "Export summary" -o text > summary.txt
```

### 3. Context Manager

**Purpose**: Manage persistent project context

**Capabilities**:
- Project file reading
- Context injection
- Automatic file discovery
- Context versioning

**Usage**:
Create `.qwen/QWEN.md` in project root:
```markdown
# Project Context
- Framework: React 18
- State: Redux Toolkit
- Backend: Node.js/Express
- Database: PostgreSQL
- Key Patterns: Container/Presentational
```

Qwen automatically reads this context.

## Parser and Analysis Tools

### 1. AST Parser

**Purpose**: Abstract Syntax Tree analysis

**Capabilities**:
- Multi-language AST support
- Code structure extraction
- Function/class mapping
- Import/export tracking

**Usage**:
```bash
qwen "Parse AST of this file and extract structure" -o text

qwen "Map all functions and their relationships" -o text
```

### 2. Type Inference

**Purpose**: Infer types in dynamically typed languages

**Capabilities**:
- JavaScript type inference
- Python type hints generation
- Variable type tracking
- Function signature analysis

**Usage**:
```bash
qwen "Infer types for this JavaScript code" -o text

qwen "Add type hints to this Python module" -o text
```

### 3. Complexity Analyzer

**Purpose**: Measure code complexity

**Capabilities**:
- Cyclomatic complexity
- Cognitive complexity
- Nesting depth
- Function length

**Usage**:
```bash
qwen "Calculate complexity metrics for this file" -o text

qwen "Find functions that exceed complexity thresholds" -o text
```

## Tool Usage Patterns

### 1. Sequential Tool Usage

```bash
# Parse
qwen "Parse codebase structure" -o text > parsed.json

# Analyze
qwen "Analyze parsed structure for patterns" -o text

# Visualize
qwen "Create dependency graph" -o text
```

### 2. Parallel Tool Execution

```bash
# Run multiple analyses in parallel
qwen "Scan for security vulnerabilities" -o text > security.json &
qwen "Calculate code metrics" -o text > metrics.json &
qwen "Detect design patterns" -o text > patterns.json &

wait
```

### 3. Iterative Deep Dive

```bash
# Level 1: Overview
qwen "Analyze project overview" -o text

# Level 2: Focus
qwen "Focus on module: [MODULE]" -o text

# Level 3: Deep
qwen "Deep analysis of file: [FILE]" -o text

# Level 4: Micro
qwen "Analyze function: [FUNCTION]" -o text
```

## Advanced Tool Features

### 1. Cross-File Analysis

Analyze relationships across multiple files:

```bash
qwen "Trace how data flows from user-input.js through processing to database" -o text

qwen "Find all files that use this function and analyze impact of changes" -o text
```

### 2. Historical Analysis

Analyze code evolution:

```bash
qwen "Analyze how this module has evolved based on commit history" -o text

qwen "Identify when performance degradation occurred" -o text
```

### 3. Impact Assessment

Assess change impact:

```bash
qwen "Assess impact of changing this API endpoint" -o text

qwen "What would break if we remove this dependency?" -o text
```

### 4. Automated Refactoring

Suggest and apply refactoring:

```bash
qwen "Suggest refactoring for this module" -o text

qwen "Apply the suggested refactoring" --yolo -o text
```

### 5. Test Coverage Analysis

```bash
qwen "Analyze test coverage and identify gaps" -o text

qwen "Suggest tests for uncovered code" -o text
```

## Tool Limitations and Considerations

### Rate Limits
- All tools subject to 2,000 requests/day limit
- Complex analyses consume more tokens
- Use conversation compression for long sessions

### File Size Limits
- Large files automatically chunked
- Maximum file size: ~10MB
- Binary files not supported (except images)

### Language Support
- Full support: JavaScript, TypeScript, Python, Java, Go
- Partial support: C++, C#, Ruby, PHP
- Limited support: Other languages

### Security Considerations
- Code sent to Qwen API
- Sensitive data should be redacted
- Review before applying automated fixes

## Best Practices

1. **Start Broad, Drill Down**: Begin with overview, then focus
2. **Use Sessions**: For complex, multi-step analyses
3. **Combine Tools**: Use multiple tools together
4. **Validate Results**: Always review tool output
5. **Manage Rate Limits**: Track usage for large projects
6. **Secure Data**: Be mindful of sensitive information

## Example: Complete Tool Workflow

```bash
# 1. Parse and understand
qwen "Parse entire codebase structure" -o text

# 2. Analyze dependencies
qwen "Analyze dependencies and create graph" -o text

# 3. Security scan
qwen "Scan for security vulnerabilities" -o text

# 4. Performance analysis
qwen "Identify performance bottlenecks" -o text

# 5. Test coverage
qwen "Analyze test coverage gaps" -o text

# 6. Generate report
qwen "Create comprehensive analysis report" -o text > final-report.txt
```

This workflow demonstrates how multiple tools work together to provide comprehensive code analysis.
