# Qwen Code Prompt Templates

Ready-to-use prompt templates for common tasks with Qwen Code CLI.

## Table of Contents

- [Code Generation](#code-generation)
- [Code Review](#code-review)
- [Test Generation](#test-generation)
- [Bug Fixing](#bug-fixing)
- [Refactoring](#refactoring)
- [Documentation](#documentation)
- [Workflow Automation](#workflow-automation)
- [Vision Analysis](#vision-analysis)
- [Architecture Analysis](#architecture-analysis)

## Code Generation

### Single File Generation

```bash
qwen "Create a [LANGUAGE] function that [DESCRIPTION]. Include proper error handling and input validation. Output complete file content." -o text
```

**Examples:**

```bash
# JavaScript
qwen "Create a JavaScript function that validates email addresses with regex. Include proper error handling and input validation. Output complete file content." -o text

# Python
qwen "Create a Python class that handles file I/O operations with context managers. Include proper error handling and type hints. Output complete file content." -o text
```

### Multi-File Component

```bash
qwen "Generate a complete [FRAMEWORK] component with the following features:
- [FEATURE 1]
- [FEATURE 2]
- [FEATURE 3]

Include:
- Main component file
- CSS/styling
- Unit tests
- README with usage examples

Output all files with proper structure." -o text
```

**Example:**

```bash
qwen "Generate a complete React component with the following features:
- User authentication state
- Form validation
- API integration

Include:
- Main component file
- CSS modules
- Unit tests with Jest
- README with usage examples

Output all files with proper structure." -o text
```

### API Endpoint

```bash
qwen "Create a [FRAMEWORK] API endpoint that:
- Handles [HTTP_METHOD] requests
- Accepts [PARAMETERS]
- Returns [RESPONSE_FORMAT]
- Includes middleware for [MIDDLEWARE]

Include:
- Route handler
- Validation schema
- Error handling
- Unit tests

Output complete implementation." -o text
```

## Code Review

### Comprehensive Review

```bash
qwen "Perform a comprehensive code review of [FILE/PATH]. Analyze:
1. Code quality and readability
2. Performance issues
3. Security vulnerabilities
4. Best practices compliance
5. Maintainability concerns
6. Test coverage

Provide specific suggestions with examples." -o text
```

### Security Audit

```bash
qwen "Conduct a security audit of [FILE/PATH]. Focus on:
1. SQL injection vulnerabilities
2. XSS prevention
3. Authentication/authorization issues
4. Data validation
5. Secure coding practices
6. OWASP Top 10 compliance

List each vulnerability with severity level and fix suggestions." -o text
```

### Performance Review

```bash
qwen "Review [FILE/PATH] for performance optimizations. Identify:
1. Time complexity issues
2. Memory leaks
3. Database query optimization
4. Caching opportunities
5. Rendering performance
6. Network request optimization

Provide before/after examples for each suggestion." -o text
```

## Test Generation

### Unit Tests

```bash
qwen "Generate comprehensive unit tests for [FILE/PATH] using [TESTING_FRAMEWORK]. Include:
1. Happy path tests
2. Edge case tests
3. Error handling tests
4. Mock external dependencies
5. Coverage of all functions/methods

Ensure tests are maintainable and follow best practices." -o text
```

**Examples:**

```bash
# Jest
qwen "Generate comprehensive unit tests for auth.js using Jest. Include:
1. Happy path tests
2. Edge case tests
3. Error handling tests
4. Mock external dependencies
5. Coverage of all functions/methods

Ensure tests are maintainable and follow best practices." -o text

# Pytest
qwen "Generate comprehensive unit tests for database.py using pytest. Include:
1. Happy path tests
2. Edge case tests
3. Error handling tests
4. Mock database connections
5. Coverage of all functions/methods

Ensure tests are maintainable and follow best practices." -o text
```

### Integration Tests

```bash
qwen "Generate integration tests for [FEATURE/API] using [TESTING_FRAMEWORK]. Test:
1. End-to-end user flows
2. API integration points
3. Database interactions
4. External service mocks
5. Error scenarios

Include setup/teardown and test data management." -o text
```

## Bug Fixing

### Bug Diagnosis

```bash
qwen "Debug this error in [FILE/PATH]:

[ERROR_MESSAGE/STACK_TRACE]

Analyze:
1. Root cause identification
2. Contributing factors
3. Impact assessment
4. Fix recommendations
5. Prevention strategies

Provide complete fix with explanation." -o text
```

### Pattern-Based Bug Fix

```bash
qwen "Fix the following bugs in [FILE/PATH]:
1. [BUG 1 - DESCRIPTION]
2. [BUG 2 - DESCRIPTION]
3. [BUG 3 - DESCRIPTION]

For each bug:
- Explain the issue
- Provide the fix
- Add comments to prevent recurrence
- Suggest related improvements

Output complete fixed file." -o text
```

## Refactoring

### Function Refactoring

```bash
qwen "Refactor [FUNCTION/METHOD] in [FILE] to:
1. Improve readability
2. Reduce complexity
3. Enhance performance
4. Follow SOLID principles
5. Add proper documentation

Maintain exact same functionality while improving code quality. Show diff of changes." -o text
```

### Architecture Refactoring

```bash
qwen "Refactor [MODULE/PACKAGE] to improve:
1. Separation of concerns
2. Dependency management
3. Module coupling
4. Code reusability
5. Testability

Provide:
- New structure diagram
- Migration plan
- Step-by-step refactoring guide
- Testing strategy

Output complete refactored code." -o text
```

## Documentation

### JSDoc Generation

```bash
qwen "Generate comprehensive JSDoc documentation for [FILE/PATH]. Include:
1. Function/method descriptions
2. Parameter types and descriptions
3. Return type documentation
4. Usage examples
5. Edge case documentation
6. @deprecated tags if applicable

Format as markdown with proper code blocks." -o text
```

### API Documentation

```bash
qwen "Create API documentation for [ENDPOINT/MODULE] in markdown format. Include:
1. Overview and purpose
2. Endpoint details (method, path, params)
3. Request/response examples
4. Error codes and messages
5. Authentication requirements
6. Rate limiting information

Use OpenAPI 3.0 format where applicable." -o text
```

### README Generation

```bash
qwen "Generate a comprehensive README.md for [PROJECT/PACKAGE] including:
1. Project description
2. Installation instructions
3. Usage examples
4. API reference
5. Configuration options
6. Contributing guidelines
7. License information

Use clear markdown formatting with badges and code examples." -o text
```

## Workflow Automation

### Git Workflow

```bash
qwen "Help me set up a Git workflow for [PROJECT_TYPE]. Include:
1. Branch strategy (main/develop/feature)
2. Commit message conventions
3. Pull request template
4. Code review process
5. CI/CD pipeline configuration
6. Release workflow

Provide step-by-step setup instructions." -o text
```

### Pull Request Preparation

```bash
qwen "Prepare a pull request for the changes in [BRANCH]. Create:
1. Descriptive title
2. Detailed description with motivation
3. List of changes
4. Screenshots/demos if applicable
5. Testing instructions
6. Checklist for reviewers

Format as markdown ready for GitHub/GitLab." -o text
```

### Commit Message Generation

```bash
qwen "Generate proper commit messages for these changes:

[CHANGES_LIST]

Follow [CONVENTIONAL_COMMITS/OTHER] format with:
- Type (feat, fix, docs, etc.)
- Scope (optional)
- Description
- Body (if needed)
- Footer (for breaking changes/issues)

Provide multiple commits if appropriate for atomic changes." -o text
```

## Vision Analysis

### Architecture Diagram Analysis

```bash
qwen "Analyze this architecture diagram and provide:
1. System overview and components
2. Data flow explanation
3. Technology stack identification
4. Potential bottlenecks
5. Scalability concerns
6. Security considerations
7. Improvement suggestions

Be specific and actionable in recommendations." -o text
```

### UI/UX Review

```bash
qwen "Review this UI mockup/screenshot and analyze:
1. Visual hierarchy
2. Usability issues
3. Accessibility concerns
4. Responsive design aspects
5. Brand consistency
6. User experience flow
7. Specific improvement recommendations

Provide actionable feedback with examples." -o text
```

### Error Screenshot Analysis

```bash
qwen "Analyze this error screenshot and provide:
1. Error type and root cause
2. Stack trace interpretation
3. Likely contributing factors
4. Step-by-step debugging guide
5. Prevention strategies
6. Similar error patterns to watch for

Be specific about file names, line numbers, and code context." -o text
```

## Architecture Analysis

### Codebase Structure

```bash
qwen "Analyze the overall architecture of this codebase. Identify:
1. High-level architecture pattern
2. Module organization and dependencies
3. Data flow and patterns
4. Technology stack usage
5. Cross-cutting concerns
6. Architectural strengths and weaknesses
7. Refactoring opportunities

Provide visual representation if helpful." -o text
```

### Dependency Analysis

```bash
qwen "Analyze dependencies in this project. Examine:
1. Direct and transitive dependencies
2. Version compatibility
3. Security vulnerabilities
4. Unused dependencies
5. Dependency updates needed
6. Bundle size impact
7. License compatibility

Provide cleanup and optimization recommendations." -o text
```

### Design Pattern Identification

```bash
qwen "Identify design patterns used in [FILE/PATH]. Document:
1. Pattern names and categories
2. Implementation examples
3. Benefits and trade-offs
4. Anti-patterns present
5. Pattern usage effectiveness
6. Improvement suggestions

Provide code examples and refactoring guidance." -o text
```

## Usage Tips

### Combining Templates

You can combine multiple templates for complex tasks:

```bash
qwen "Generate a React component (use Multi-File Component template) with comprehensive tests (use Unit Tests template) and full documentation (use JSDoc template). Output organized by file type." -o text
```

### Customization

Modify templates by:
1. Replacing placeholders in [BRACKETS]
2. Adding specific requirements
3. Including project context
4. Specifying output format preferences

### Session Usage

For iterative tasks, use session management:

```bash
# Start analysis
qwen "Analyze this large codebase structure" -o text

# Continue in same session
qwen -r 0 "Focus on the authentication module next" -o text

# Further refinement
qwen -r 0 "Suggest refactoring for the identified issues" -o text
```

## Best Practices

1. **Be Specific**: Replace all [BRACKET] placeholders with concrete details
2. **Provide Context**: Include relevant file paths, error messages, or code snippets
3. **Specify Format**: Use `-o text` for readability, `-o json` for programmatic use
4. **Use Sessions**: For multi-step analyses, maintain conversation context
5. **Validate Output**: Always review generated code before applying
6. **Combine Tools**: Use both Gemini and Qwen for comprehensive analysis

## Rate Limit Optimization

For batch operations:

```bash
# Use compression for long sessions
qwen -c 6000 "Analyze entire codebase" -o text

# Run in background for large tasks
qwen "Generate documentation for all modules" -o text &
```

## Example Workflows

### New Feature Development

```bash
# 1. Understand existing code
qwen "Analyze the user management module" -o text

# 2. Generate new feature
qwen "Create a password reset feature for the auth module" -o text

# 3. Generate tests
qwen "Generate comprehensive tests for the password reset feature" -o text

# 4. Review and refine
qwen "Review the implementation for security issues" -o text
```

### Bug Fix Workflow

```bash
# 1. Diagnose
qwen "Debug this error: [ERROR]" -o text

# 2. Fix
qwen "Apply the fix to [FILE]" -o text

# 3. Test
qwen "Generate tests to verify the fix" -o text

# 4. Document
qwen "Update documentation about this bug fix" -o text
```
