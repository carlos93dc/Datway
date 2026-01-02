# CLAUDE.md - AI Assistant Guide for {PROJECT_NAME}

## Repository Overview

**Project Name:** {PROJECT_NAME}
**Repository:** {REPOSITORY_URL}
**Current State:** {PROJECT_STATE} (e.g., Early stage, Production, Active development)
**License:** {LICENSE_TYPE} (e.g., MIT, Apache 2.0, GPL)

This document provides comprehensive guidance for AI assistants working on the {PROJECT_NAME} codebase. It outlines the project structure, development workflows, coding conventions, and best practices to maintain consistency and quality.

---

## Table of Contents

1. [Project Status & Architecture](#project-status--architecture)
2. [Development Environment](#development-environment)
3. [Git Workflow](#git-workflow)
4. [Code Conventions](#code-conventions)
5. [File Structure Guidelines](#file-structure-guidelines)
6. [Testing Strategy](#testing-strategy)
7. [Documentation Standards](#documentation-standards)
8. [Common Tasks](#common-tasks)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Status & Architecture

### Current State
- **Status:** {CURRENT_STATUS} (e.g., Initial setup, Alpha, Beta, Production)
- **Current Files:** {DESCRIBE_CURRENT_STATE}
- **Technology Stack:** {TECH_STACK} (e.g., React, Node.js, Python/Django, etc.)
- **Build System:** {BUILD_SYSTEM} (e.g., Webpack, Vite, Maven, Gradle)

### Planned Architecture
{DESCRIBE_ARCHITECTURE}
- Clean and modular code architecture
- Best practices implementation
- Scalable design patterns
- Comprehensive documentation

### Key Principles
1. **Clean Code:** Write self-documenting code with clear intent
2. **Modularity:** Separate concerns and create reusable components
3. **Scalability:** Design for growth from the start
4. **Documentation:** Maintain up-to-date documentation at all levels

---

## Development Environment

### Prerequisites
- **Git:** Version control
- **{PRIMARY_LANGUAGE}:** Version {VERSION_NUMBER} or higher
- **Package Manager:** {PACKAGE_MANAGER} (e.g., npm, yarn, pip, maven)

### Initial Setup
```bash
git clone {REPOSITORY_URL}
cd {PROJECT_NAME}
```

### Setup Steps
```bash
{INSTALL_COMMAND}      # Install dependencies
{DEV_COMMAND}          # Development server
{BUILD_COMMAND}        # Production build
{TEST_COMMAND}         # Run tests
{LINT_COMMAND}         # Code linting
```

---

## Git Workflow

### Branch Naming Convention
- **Feature branches:** `feature/descriptive-name`
- **Bug fixes:** `bugfix/issue-description`
- **Hotfixes:** `hotfix/critical-issue`
- **Claude AI branches:** `claude/task-description-{sessionId}`

### Commit Message Format
Follow conventional commits:
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add user authentication system
fix(api): resolve timeout issue in data fetching
docs(readme): update installation instructions
refactor(utils): simplify data validation logic
```

### Pull Request Process
1. Create feature branch from main
2. Make changes with clear, atomic commits
3. Write descriptive commit messages
4. Push to remote branch
5. Create pull request with detailed description
6. Address review feedback
7. Merge when approved

---

## Code Conventions

### General Principles
1. **DRY (Don't Repeat Yourself):** Avoid code duplication
2. **KISS (Keep It Simple, Stupid):** Prefer simple solutions
3. **YAGNI (You Aren't Gonna Need It):** Don't add unnecessary features
4. **Separation of Concerns:** Each module should have a single responsibility

### Language-Specific Guidelines

#### JavaScript/TypeScript (if applicable)
- Use **ES6+** modern syntax
- Prefer **const** over **let**, avoid **var**
- Use **arrow functions** for callbacks
- Use **async/await** over promises when possible
- Use **template literals** for string interpolation
- Prefer **destructuring** for object/array access

#### Python (if applicable)
- Follow **PEP 8** style guide
- Use **type hints** for function signatures
- Prefer **list comprehensions** over loops when appropriate
- Use **context managers** for resource management
- Write **docstrings** for all public functions/classes

#### {OTHER_LANGUAGE} (customize as needed)
{ADD_LANGUAGE_SPECIFIC_GUIDELINES}

### Naming Conventions
- **Variables/Functions:** {NAMING_STYLE} (e.g., camelCase, snake_case)
- **Classes/Components:** {NAMING_STYLE} (e.g., PascalCase)
- **Constants:** {NAMING_STYLE} (e.g., UPPER_SNAKE_CASE)
- **Files:** {NAMING_STYLE} (e.g., kebab-case, snake_case)
- **Directories:** {NAMING_STYLE} (e.g., kebab-case)

### Code Style
- **Indentation:** {INDENT_SIZE} spaces (no tabs)
- **Line Length:** Max {MAX_LINE_LENGTH} characters
- **Semicolons:** {USE_SEMICOLONS} (e.g., Use them, Optional)
- **Quotes:** {QUOTE_STYLE} (e.g., Single quotes, Double quotes)
- **Trailing Commas:** {TRAILING_COMMAS} (e.g., Use in multi-line)

---

## File Structure Guidelines

### Recommended Project Structure
```
{PROJECT_NAME}/
├── .github/              # GitHub workflows and templates
│   ├── workflows/        # CI/CD workflows
│   └── ISSUE_TEMPLATE/   # Issue templates
├── src/                  # Source code
│   ├── components/       # Reusable components
│   ├── services/         # Business logic and API services
│   ├── utils/            # Utility functions
│   ├── config/           # Configuration files
│   ├── models/           # Data models
│   ├── controllers/      # Route controllers
│   └── index.{EXT}       # Entry point
├── tests/                # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                 # Additional documentation
├── public/               # Static assets (if web project)
├── scripts/              # Build and utility scripts
├── .gitignore            # Git ignore rules
├── {LINTER_CONFIG}       # Linter configuration
├── {FORMATTER_CONFIG}    # Formatter configuration
├── {PACKAGE_FILE}        # Project dependencies
├── README.md             # User-facing documentation
├── CLAUDE.md             # AI assistant documentation (this file)
└── CONTRIBUTING.md       # Contribution guidelines
```

### File Organization Principles
1. **Group by Feature:** Related files should be close together
2. **Clear Naming:** File names should indicate their purpose
3. **Index Files:** Use index files for clean imports
4. **Test Proximity:** Keep tests near the code they test

---

## Testing Strategy

### Testing Levels
1. **Unit Tests:** Test individual functions/components
2. **Integration Tests:** Test module interactions
3. **E2E Tests:** Test complete user workflows

### Testing Guidelines
- Write tests for all new features
- Maintain minimum {COVERAGE_THRESHOLD}% code coverage
- Follow AAA pattern: Arrange, Act, Assert
- Use descriptive test names
- Mock external dependencies

### Test File Naming
- Unit tests: `{NAMING_PATTERN}` (e.g., component-name.test.js)
- Integration tests: `{NAMING_PATTERN}` (e.g., feature-name.integration.test.js)
- E2E tests: `{NAMING_PATTERN}` (e.g., user-flow.e2e.test.js)

---

## Documentation Standards

### Code Comments
- **When to Comment:**
  - Complex algorithms
  - Non-obvious business logic
  - Workarounds and hacks
  - Public API functions
- **When NOT to Comment:**
  - Obvious code
  - Self-explanatory functions
  - Redundant explanations

### Documentation Format
{ADD_LANGUAGE_SPECIFIC_DOC_FORMAT}

**Example for JavaScript/TypeScript (JSDoc):**
```javascript
/**
 * Fetches user data from the API
 * @param {string} userId - The unique user identifier
 * @param {Object} options - Optional configuration
 * @param {boolean} options.includeProfile - Include profile data
 * @returns {Promise<User>} The user object
 * @throws {Error} If user not found
 */
async function getUserData(userId, options = {}) {
  // Implementation
}
```

**Example for Python (Docstrings):**
```python
def get_user_data(user_id: str, include_profile: bool = False) -> dict:
    """
    Fetches user data from the API.

    Args:
        user_id: The unique user identifier
        include_profile: Whether to include profile data

    Returns:
        Dictionary containing user data

    Raises:
        ValueError: If user not found
    """
    # Implementation
```

### README Updates
- Keep README.md updated with project changes
- Include setup instructions
- Document available scripts
- Provide usage examples

---

## Common Tasks

### Adding a New Feature
1. Create feature branch: `git checkout -b feature/feature-name`
2. Create necessary files in appropriate directories
3. Implement feature following code conventions
4. Write tests for the feature
5. Update documentation
6. Commit with descriptive message
7. Push and create pull request

### Fixing a Bug
1. Create bugfix branch: `git checkout -b bugfix/bug-description`
2. Write failing test that reproduces the bug
3. Fix the bug
4. Verify test passes
5. Commit and create pull request

### Refactoring Code
1. Ensure existing tests pass
2. Make incremental changes
3. Run tests after each change
4. Update documentation if needed
5. Commit with clear refactor message

### Adding Dependencies
1. Evaluate necessity and security
2. Check for lighter alternatives
3. Install with `{INSTALL_PACKAGE_COMMAND}`
4. Document usage in relevant files
5. Update {PACKAGE_FILE} (automatic)

---

## AI Assistant Guidelines

### Before Making Changes
1. **Read Existing Code:** Always read files before modifying
2. **Understand Context:** Review related files and dependencies
3. **Check Git Status:** Know current branch and changes
4. **Review Recent Commits:** Understand recent development direction

### During Development
1. **Follow Conventions:** Adhere to established patterns in the codebase
2. **Write Clean Code:** Prioritize readability and maintainability
3. **Be Minimal:** Only make requested changes, avoid over-engineering
4. **Test Changes:** Verify code works as expected
5. **Document Changes:** Update relevant documentation

### Code Quality Checklist
- [ ] Code follows project conventions
- [ ] No unnecessary complexity added
- [ ] Error handling is appropriate
- [ ] No security vulnerabilities introduced
- [ ] Performance considerations addressed
- [ ] Code is self-documenting or well-commented
- [ ] Tests written/updated
- [ ] Documentation updated

### Security Considerations
- Never commit sensitive data (API keys, passwords, tokens)
- Validate all user inputs
- Use parameterized queries for database operations
- Implement proper authentication and authorization
- Keep dependencies updated
- Follow OWASP security guidelines

### Performance Best Practices
- Avoid premature optimization
- Profile before optimizing
- Use appropriate data structures
- Minimize network requests
- Implement caching where appropriate
- Lazy load resources when possible

### Git Operations for AI Assistants
- **Always develop on designated feature branches**
- **Use descriptive commit messages**
- **Push to correct branch:** `git push -u origin branch-name`
- **Branches must start with `claude/` when created by AI**
- **Retry network operations with exponential backoff**
- **Never force push to main/master**
- **Create pull requests with detailed descriptions**

### Common Pitfalls to Avoid
1. **Over-engineering:** Don't add features not requested
2. **Premature abstraction:** Three uses minimum before abstracting
3. **Ignoring existing patterns:** Follow established code style
4. **Breaking changes:** Maintain backward compatibility
5. **Poor error messages:** Provide actionable error information
6. **Skipping tests:** Always verify changes work
7. **Incomplete cleanup:** Remove unused code and dependencies

### Communication Style
- Be concise and technical
- Explain complex decisions
- Ask clarifying questions when requirements are unclear
- Report issues found during development
- Suggest improvements when appropriate

---

## Project Evolution Tracking

### Version History
- **{VERSION}** ({DATE}): {DESCRIPTION}

### Technology Decisions Log
As the project evolves, document key technology choices here:
- **Date:** {DATE}
- **Choice:** {TECHNOLOGY_OR_APPROACH}
- **Rationale:** {WHY_THIS_CHOICE}
- **Alternatives Considered:** {OTHER_OPTIONS}

### Future Considerations
{LIST_FUTURE_PLANS}

---

## Quick Reference

### Useful Git Commands
```bash
# Check current branch and status
git status

# Create and switch to new branch
git checkout -b feature/new-feature

# Stage and commit changes
git add .
git commit -m "feat: descriptive message"

# Push to remote
git push -u origin feature/new-feature

# Pull latest changes
git pull origin main

# View commit history
git log --oneline -10
```

### Project-Specific Commands
```bash
{ADD_PROJECT_SPECIFIC_COMMANDS}
```

---

## Contact & Support

**Project Owner:** {OWNER_NAME} (@{GITHUB_USERNAME})
**Repository:** {REPOSITORY_URL}
**Issues:** Report issues on GitHub Issues tab

---

## Document Maintenance

**Last Updated:** {CURRENT_DATE}
**Maintained By:** AI Assistants and Project Contributors
**Review Frequency:** Update when significant changes occur

**Update Triggers:**
- New technology stack decisions
- Project structure changes
- New conventions adopted
- Development workflow modifications
- Addition of new tools or dependencies

---

## Appendix: Additional Resources

### Recommended Reading
- [Clean Code by Robert C. Martin](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [The Pragmatic Programmer](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)
- {ADD_TECHNOLOGY_SPECIFIC_RESOURCES}

### Useful Tools
- **Code Quality:** {QUALITY_TOOLS} (e.g., ESLint, Prettier, SonarQube)
- **Testing:** {TESTING_TOOLS} (e.g., Jest, Pytest, JUnit)
- **Documentation:** {DOC_TOOLS} (e.g., JSDoc, Sphinx, JavaDoc)
- **Version Control:** Git, GitHub
- **CI/CD:** {CI_CD_TOOLS} (e.g., GitHub Actions, Jenkins, CircleCI)

### Learning Resources
{ADD_LEARNING_RESOURCES}

---

## How to Use This Template

1. **Find and Replace:** Use your editor's find-and-replace to update all `{PLACEHOLDER}` values
2. **Customize Sections:** Modify sections to match your project's specific needs
3. **Remove Irrelevant Content:** Delete sections that don't apply to your project
4. **Add Project-Specific Info:** Include any unique workflows or conventions
5. **Keep Updated:** Review and update this document as your project evolves

### Placeholder Reference

| Placeholder | Example Value | Description |
|------------|---------------|-------------|
| `{PROJECT_NAME}` | "MyAwesomeApp" | Your project name |
| `{REPOSITORY_URL}` | "https://github.com/user/repo" | GitHub repository URL |
| `{PROJECT_STATE}` | "Active development" | Current project stage |
| `{LICENSE_TYPE}` | "MIT" | License type |
| `{TECH_STACK}` | "React, Node.js, PostgreSQL" | Technologies used |
| `{PACKAGE_MANAGER}` | "npm" or "yarn" | Package manager |
| `{PRIMARY_LANGUAGE}` | "Node.js" or "Python" | Main programming language |
| `{OWNER_NAME}` | "John Doe" | Project owner name |
| `{GITHUB_USERNAME}` | "johndoe" | GitHub username |

---

*This document is a living guide that should evolve with the project. All contributors are encouraged to suggest improvements and updates.*
