# Qwen Code Skill for Claude Code

A Claude Code skill that enables effective use of Qwen Code CLI as a powerful auxiliary tool for code understanding, editing, and workflow automation.

## What This Skill Does

This skill teaches Claude Code how to wield Qwen Code CLI for:

- **Code Understanding** - Query and modify large codebases beyond traditional context limits
- **Code Editing** - Intelligent code modifications and refactoring
- **Workflow Automation** - Handle Git operations, pull requests, and complex tasks
- **Test Generation** - Unit tests, integration tests with enhanced parser
- **Architecture Analysis** - Deep codebase investigation optimized for Qwen-Coder
- **Vision Support** - Automatic image detection and vision-capable model switching

## Installation

Copy the skill directory to your Claude Code skills folder:

```bash
# Clone the repo
git clone https://github.com/your-org/qwen_code_skill.git

# Copy to Claude Code skills directory
cp -r qwen_code_skill ~/.claude/skills/qwen-code
```

Or manually create `~/.claude/skills/qwen-code/` and copy the files.

## Prerequisites

- [Qwen Code CLI](https://github.com/QwenLM/qwen-code) installed
- Node.js 20+ required
- Qwen OAuth authentication configured

```bash
# Install Qwen Code CLI
npm install -g @qwen-code/qwen-code@latest

# Authenticate
qwen  # First run prompts for auth
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill definition - when to use, core instructions |
| `reference.md` | Complete CLI command and flag reference |
| `templates.md` | Reusable prompt templates for common tasks |
| `patterns.md` | Integration patterns and workflows |
| `tools.md` | Qwen's built-in tools documentation |

## Usage

Once installed, Claude Code automatically uses this skill when appropriate. Just ask:

```
"Use Qwen to explain this codebase structure"
"Have Qwen help me refactor this function"
"Get Qwen to generate unit tests for this module"
"Ask Qwen to handle this Git workflow"
"Use Qwen's vision capability to analyze this diagram"
```

## Key Features

### Enhanced Code Understanding

- Query large codebases beyond traditional context limits
- Intelligent code modifications and refactoring
- Enhanced parser optimized for Qwen-Coder models

### Workflow Automation

- Git operations and pull request handling
- Complex operational task automation
- Session management with conversation compression

### Vision Model Support

- Automatic image detection
- Switch to vision-capable models when needed
- Diagram and screenshot analysis

### Prompt Templates

Ready-to-use templates for:
- Code generation (single-file, multi-file, components)
- Code review (comprehensive, security, performance)
- Test generation (unit, integration)
- Refactoring and optimization
- Documentation generation

### Integration Patterns

- **Generate-Review-Fix** - Quality assurance cycle
- **Background Execution** - Parallel task processing
- **Model Selection** - Vision vs standard decision tree
- **Rate Limit Handling** - Strategies for free tier limits

## Quick Reference

```bash
# Basic code understanding
qwen "Explain this codebase structure" -o text

# Code refactoring
qwen "Refactor this function for better performance" -o text

# Test generation
qwen "Generate unit tests for this module" -o text

# Workflow automation
qwen "Help me create a pull request for these changes" -o text

# Vision analysis
qwen "Analyze this architecture diagram" -o text

# Session management
qwen --list-sessions
qwen -r [index] "Continue our previous discussion"
```

## Why Use Qwen Code from Claude Code?

| Use Case | Benefit |
|----------|---------|
| Large codebase analysis | Handle massive codebases beyond context limits |
| Workflow automation | Automated Git operations and PR management |
| Vision capabilities | Image and diagram understanding |
| Enhanced parser | Optimized specifically for code understanding |
| Session persistence | Conversation compression and token management |

### Combined with Gemini CLI

For enhanced code quality, use both Gemini and Qwen Code together:

```bash
# Dual AI Code Review
gemini "Review this code for security issues" -o text
qwen "Review this code for performance optimizations" -o text
```

This combination provides:
- **Gemini**: Web search, different AI perspective, architecture analysis
- **Qwen Code**: Enhanced code understanding, Git workflow automation, vision support

Both tools have identical usage patterns and 2,000 requests/day free tier.

## Free Tier Options

- **Daily Limit**: 2,000 requests/day
- **Rate Limit**: 60 requests/minute
- **Authentication**: Qwen OAuth (same as Gemini CLI)

## License

MIT
