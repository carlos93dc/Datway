# CLAUDE.md - AI Assistant Guide for Datway

## Repository Overview

**Project Name:** Datway
**Repository:** https://github.com/carlos93dc/Datway
**Current State:** Early stage - foundational setup
**License:** MIT

This document provides comprehensive guidance for AI assistants working on the Datway codebase. It outlines the project structure, development workflows, coding conventions, and best practices to maintain consistency and quality.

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
- **Status:** Initial setup phase
- **Current Files:** README.md only
- **Technology Stack:** To be determined based on project requirements
- **Build System:** Not yet configured

### Planned Architecture
As mentioned in the README, this project aims to follow:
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
- **Node.js:** Version 18.x or higher (recommended)
- **Package Manager:** npm or yarn

### Initial Setup
```bash
git clone https://github.com/carlos93dc/Datway.git
cd Datway
```

### Future Setup Steps (when package.json exists)
```bash
npm install          # or yarn install
npm run dev          # Development server
npm run build        # Production build
npm run test         # Run tests
npm run lint         # Code linting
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

### JavaScript/TypeScript Guidelines (when applicable)
- Use **ES6+** modern syntax
- Prefer **const** over **let**, avoid **var**
- Use **arrow functions** for callbacks
- Use **async/await** over promises when possible
- Use **template literals** for string interpolation
- Prefer **destructuring** for object/array access

### Naming Conventions
- **Variables/Functions:** camelCase (`getUserData`, `isValid`)
- **Classes/Components:** PascalCase (`UserManager`, `DataProcessor`)
- **Constants:** UPPER_SNAKE_CASE (`MAX_RETRIES`, `API_BASE_URL`)
- **Files:** kebab-case for utilities (`data-validator.js`), PascalCase for components (`UserProfile.jsx`)
- **Directories:** kebab-case (`user-management`, `api-services`)

### Code Style
- **Indentation:** 2 spaces (no tabs)
- **Line Length:** Max 100 characters (flexible for readability)
- **Semicolons:** Use them (configurable via linter)
- **Quotes:** Single quotes for strings (unless template literals)
- **Trailing Commas:** Use in multi-line objects/arrays

---

## File Structure Guidelines

### Recommended Project Structure
```
Datway/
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
│   └── index.js          # Entry point
├── tests/                # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                 # Additional documentation
├── public/               # Static assets (if web project)
├── scripts/              # Build and utility scripts
├── .gitignore            # Git ignore rules
├── .eslintrc.js          # ESLint configuration
├── .prettierrc           # Prettier configuration
├── package.json          # Project dependencies
├── README.md             # User-facing documentation
├── CLAUDE.md             # AI assistant documentation (this file)
└── CONTRIBUTING.md       # Contribution guidelines
```

### File Organization Principles
1. **Group by Feature:** Related files should be close together
2. **Clear Naming:** File names should indicate their purpose
3. **Index Files:** Use index.js for clean imports
4. **Test Proximity:** Keep tests near the code they test

---

## Testing Strategy

### Testing Levels
1. **Unit Tests:** Test individual functions/components
2. **Integration Tests:** Test module interactions
3. **E2E Tests:** Test complete user workflows

### Testing Guidelines
- Write tests for all new features
- Maintain minimum 80% code coverage
- Follow AAA pattern: Arrange, Act, Assert
- Use descriptive test names
- Mock external dependencies

### Test File Naming
- Unit tests: `component-name.test.js`
- Integration tests: `feature-name.integration.test.js`
- E2E tests: `user-flow.e2e.test.js`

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

### JSDoc for Functions (TypeScript/JavaScript)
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
3. Install with `npm install package-name`
4. Document usage in relevant files
5. Update package.json (automatic)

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
- **v0.1.0** (Current): Initial repository setup with README.md

### Technology Decisions Log
As the project evolves, document key technology choices here:
- **Date:** Decision made
- **Choice:** Technology/approach selected
- **Rationale:** Why this choice was made
- **Alternatives Considered:** What else was evaluated

### Future Considerations
- Determine primary technology stack (Frontend/Backend framework)
- Set up CI/CD pipeline
- Configure linting and formatting tools
- Establish testing framework
- Set up deployment process
- Configure monitoring and logging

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

### Project-Specific Commands (to be added)
```bash
# Add commands here as project structure is established
```

---

## Contact & Support

**Project Owner:** Carlos (@carlos93dc)
**Repository:** https://github.com/carlos93dc/Datway
**Issues:** Report issues on GitHub Issues tab

---

## Document Maintenance

**Last Updated:** 2026-01-02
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
- [You Don't Know JS (book series)](https://github.com/getify/You-Dont-Know-JS)

### Useful Tools
- **Code Quality:** ESLint, Prettier, SonarQube
- **Testing:** Jest, Mocha, Cypress
- **Documentation:** JSDoc, TypeDoc, Storybook
- **Version Control:** Git, GitHub
- **CI/CD:** GitHub Actions, Jenkins, CircleCI

### Learning Resources
- [MDN Web Docs](https://developer.mozilla.org/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Git Documentation](https://git-scm.com/doc)

---

*This document is a living guide that should evolve with the project. All contributors are encouraged to suggest improvements and updates.*
