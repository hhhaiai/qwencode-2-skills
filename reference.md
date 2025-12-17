# Qwen Code CLI Reference

Complete reference for Qwen Code CLI commands, flags, and usage patterns.

## Installation

### Via npm (Recommended)
```bash
npm install -g @qwen-code/qwen-code@latest
```

### Verify Installation
```bash
qwen --version
```

## Basic Usage

### Start Interactive Session
```bash
qwen
```

### Single Prompt Execution
```bash
qwen "Your prompt here" -o text
```

### JSON Output
```bash
qwen "Your prompt here" -o json
```

## Command Flags

### Output Format

| Flag | Description | Example |
|------|-------------|---------|
| `-o text` | Human-readable text output (default) | `qwen "Explain this" -o text` |
| `-o json` | JSON output with metadata | `qwen "Explain this" -o json` |

### Session Management

| Flag | Description | Example |
|------|-------------|---------|
| `--list-sessions` | List all saved sessions | `qwen --list-sessions` |
| `-r, --resume` | Resume specific session | `qwen -r 0 "continue"` |
| `-c, --compress` | Set compression threshold (tokens) | `qwen -c 4000 "analyze"` |

### Model Selection

| Flag | Description | Example |
|------|-------------|---------|
| `-m, --model` | Specify model variant | `qwen -m qwen-vl-max "analyze image"` |
| `--vision` | Force vision mode | `qwen --vision "analyze diagram"` |

### Configuration

| Flag | Description | Example |
|------|-------------|---------|
| `--config` | Specify config file | `qwen --config ~/.qwen/custom.json` |
| `--verbose` | Enable verbose logging | `qwen --verbose "debug this"` |

## Model Variants

### Standard Models
- `qwen-turbo` - Fastest, for simple tasks
- `qwen-plus` - Balanced speed and quality
- `qwen-max` - Highest quality, slower

### Vision Models
- `qwen-vl-turbo` - Fast vision processing
- `qwen-vl-plus` - Balanced vision capabilities
- `qwen-vl-max` - Best vision quality

### Coder Models
- `qwen-coder-turbo` - Fast code generation
- `qwen-coder-plus` - Balanced code tasks
- `qwen-coder-max` - Best code quality

## Common Use Cases

### Code Understanding

#### Explain Codebase Structure
```bash
qwen "Explain the overall architecture and structure of this project" -o text

qwen "What are the main modules and how do they interact?" -o text

qwen "Identify the entry points and data flow" -o text
```

#### Deep Code Analysis
```bash
qwen "Analyze the authentication system implementation" -o text

qwen "Find all database queries and suggest optimizations" -o text

qwen "Identify potential security vulnerabilities in this code" -o text
```

### Code Editing

#### Refactoring
```bash
qwen "Refactor this function to be more efficient and readable" -o text

qwen "Convert this callback-based code to async/await" -o text

qwen "Optimize this SQL query for better performance" -o text
```

#### Bug Fixing
```bash
qwen "Find and fix the bug in this function" -o text

qwen "Debug this error: [paste error]" -o text

qwen "Suggest improvements to prevent null pointer exceptions" -o text
```

### Test Generation

#### Unit Tests
```bash
qwen "Generate Jest unit tests for this module" -o text

qwen "Create pytest tests for this Python class" -o text

qwen "Write Go unit tests for this package" -o text
```

#### Integration Tests
```bash
qwen "Generate integration tests for the API endpoints" -o text

qwen "Create end-to-end tests for the user flow" -o text
```

### Documentation

#### Code Documentation
```bash
qwen "Generate JSDoc for all functions in this file" -o text

qwen "Create API documentation for this module" -o text

qwen "Write a README section explaining this feature" -o text
```

#### Technical Documentation
```bash
qwen "Document the deployment process" -o text

qwen "Create a migration guide for this update" -o text
```

### Workflow Automation

#### Git Operations
```bash
qwen "Help me create a feature branch and commit changes" -o text

qwen "Handle this merge conflict" -o text

qwen "Prepare a pull request with proper description" -o text
```

#### CI/CD
```bash
qwen "Create a GitHub Actions workflow for this project" -o text

qwen "Suggest improvements to the CI pipeline" -o text
```

### Vision Analysis

#### Diagram Analysis
```bash
qwen "Analyze this architecture diagram and suggest improvements" -o text

qwen "Explain the system flow shown in this diagram" -o text
```

#### Screenshot Review
```bash
qwen "Review this UI mockup and suggest improvements" -o text

qwen "Analyze this error screenshot and suggest solutions" -o text
```

## Session Management

### List Sessions
```bash
qwen --list-sessions
```

Output example:
```
Sessions:
[0] Codebase analysis - 2 hours ago
[1] Refactoring session - 1 day ago
[2] Testing strategy - 3 days ago
```

### Resume Session
```bash
qwen -r 0 "Continue the analysis from where we left off"
```

### Session with Compression
```bash
qwen -c 4000 "Analyze large codebase" -o text
```
Compresses conversation when it exceeds 4000 tokens.

## Authentication

### First Run Setup
```bash
qwen
# Prompts for OAuth authentication
# Redirects to browser for login
# Returns to CLI when complete
```

### Check Authentication Status
```bash
qwen --version
```

### Re-authenticate
```bash
qwen --auth
```

## Configuration Files

### Default Location
`~/.qwen/settings.json`

### Example Configuration
```json
{
  "model": "qwen-coder-plus",
  "output": "text",
  "compression": 4000,
  "vision": true,
  "rateLimit": {
    "requestsPerDay": 2000,
    "requestsPerMinute": 60
  }
}
```

### Project-Specific Config
Create `.qwen/config.json` in project root:
```json
{
  "model": "qwen-coder-max",
  "compression": 6000,
  "contextFile": "QWEN.md"
}
```

## Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `QWEN_API_KEY` | API key for direct access | `export QWEN_API_KEY=sk-...` |
| `QWEN_MODEL` | Default model | `export QWEN_MODEL=qwen-coder-plus` |
| `QWEN_CONFIG` | Config file path | `export QWEN_CONFIG=~/.qwen/custom.json` |

## Rate Limiting

### Free Tier Limits
- **Requests per day**: 2,000
- **Requests per minute**: 60

### Rate Limit Handling
Qwen CLI automatically:
- Displays remaining quota
- Implements exponential backoff
- Retries failed requests

### Monitor Usage
```bash
qwen "Status" -o json | jq '.stats.rateLimit'
```

## Error Handling

### Common Errors

#### Authentication Error
```bash
Error: Not authenticated
Solution: Run `qwen --auth`
```

#### Rate Limit Exceeded
```bash
Error: Rate limit exceeded
Solution: Wait or upgrade plan
```

#### Model Not Available
```bash
Error: Model not found
Solution: Check model name spelling
```

### Debug Mode
```bash
qwen --verbose "your prompt" 2>&1 | tee debug.log
```

## Output Examples

### Text Output
```bash
$ qwen "Explain this function" -o text

This function implements a binary search algorithm. Here's what it does:

1. Takes a sorted array and target value as parameters
2. Sets left and right pointers to array boundaries
3. Iteratively splits search space in half
4. Returns index if found, -1 otherwise

Time Complexity: O(log n)
Space Complexity: O(1)
```

### JSON Output
```bash
$ qwen "Explain this function" -o json
```

```json
{
  "response": "This function implements a binary search algorithm...",
  "stats": {
    "model": "qwen-coder-plus",
    "tokens": {
      "input": 156,
      "output": 234,
      "total": 390
    },
    "tools": {
      "byName": {
        "code_parser": 3,
        "file_reader": 1
      }
    },
    "vision": {
      "enabled": false,
      "model": null
    },
    "rateLimit": {
      "remaining": 1847,
      "resetsIn": 3420
    }
  }
}
```

## Best Practices

### Prompting
1. **Be specific**: "Generate Jest tests" not "generate tests"
2. **Provide context**: Include relevant code or files
3. **Specify output format**: "-o json" for programmatic use
4. **Use sessions**: For long-running analyses

### Performance
1. **Choose appropriate model**: Use turbo for simple tasks
2. **Enable compression**: For long conversations
3. **Batch operations**: Group related requests
4. **Use background mode**: For lengthy analyses

### Error Handling
1. **Check authentication**: Before running batch jobs
2. **Monitor rate limits**: Track usage with JSON output
3. **Validate output**: Review generated code
4. **Use verbose mode**: For debugging issues

## Integration Examples

### With Other Tools

#### Using jq for JSON Processing
```bash
qwen "List all functions" -o json | jq '.response'
```

#### Piping to Files
```bash
qwen "Generate tests" -o text > tests.txt
```

#### Background Processing
```bash
qwen "Analyze large codebase" -o text &
PID=$!
# Do other work
wait $PID
```

## Advanced Features

### Conversation Compression
Automatically summarizes long conversations:
```bash
qwen -c 4000 "Long analysis"  # Compress at 4000 tokens
```

### Vision Integration
Automatic image detection:
```bash
qwen "Analyze this"  # Auto-switches to vision model if image detected
```

### Batch Mode
```bash
for file in *.js; do
  qwen "Review $file" -o text >> reviews.txt
done
```

### Script Integration
```bash
#!/bin/bash
RESPONSE=$(qwen "$1" -o json)
echo "$RESPONSE" | jq -r '.response'
```
