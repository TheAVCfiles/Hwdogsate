# ADHD Copilot Prompt Library

A curated collection of prompt recipes designed for ADHD creators to maximize productivity with GitHub Copilot. These prompts help reduce cognitive load, maintain focus, and accelerate development workflows.

## Table of Contents
- [Coding Prompts](#coding-prompts)
- [Documentation Prompts](#documentation-prompts)
- [Onboarding Prompts](#onboarding-prompts)
- [Debugging Prompts](#debugging-prompts)
- [Strategy & Planning Prompts](#strategy--planning-prompts)
- [QA & Testing Prompts](#qa--testing-prompts)
- [Workflow Optimization Prompts](#workflow-optimization-prompts)

---

## Coding Prompts

### Quick Function Implementation
```
Create a [function/method] that [specific task] with clear parameter names and inline comments explaining each step.
```

### Refactor for Clarity
```
Refactor this code to be more readable with:
- Descriptive variable names
- Single responsibility functions
- Clear comments for complex logic
```

### Add Error Handling
```
Add comprehensive error handling to this code with:
- Try-catch blocks
- Meaningful error messages
- Fallback behavior
```

### Code Template Generation
```
Generate a boilerplate template for [component type] following these patterns:
- [pattern 1]
- [pattern 2]
Include TODO comments for customization points.
```

---

## Documentation Prompts

### Create README Section
```
Write a clear README section for [feature/module] that includes:
- Purpose and use case
- Quick start example
- Configuration options
- Common troubleshooting tips
```

### API Documentation
```
Generate API documentation for this function/endpoint including:
- Description of what it does
- Parameters with types and examples
- Return values
- Example usage
- Error conditions
```

### Inline Code Comments
```
Add clear inline comments to this code explaining:
- What each section does
- Why we made specific choices
- Any gotchas or edge cases
Keep comments concise and helpful.
```

### Create How-To Guide
```
Create a step-by-step how-to guide for [task] that:
- Lists prerequisites
- Breaks down into small, actionable steps
- Includes code examples
- Addresses common mistakes
```

---

## Onboarding Prompts

### New Contributor Guide
```
Create an onboarding checklist for new contributors covering:
- Repository setup
- Development environment
- Key concepts and architecture
- First contribution steps
- Where to ask for help
```

### Explain Architecture
```
Explain this [component/module/system] architecture in simple terms:
- What problem it solves
- Main components and their relationships
- Data flow
- Key design decisions
Use diagrams or ASCII art if helpful.
```

### Setup Instructions
```
Write clear setup instructions for [environment/tool] that:
- Lists all prerequisites
- Provides step-by-step installation
- Includes verification steps
- Troubleshoots common setup issues
```

---

## Debugging Prompts

### Diagnose Error
```
Help me debug this error: [error message]
Context: [what I was trying to do]
Code: [relevant code snippet]
Provide:
- Likely causes
- Step-by-step debugging approach
- Potential fixes
```

### Add Debug Logging
```
Add strategic debug logging to this code to help trace:
- Input values
- Decision points
- Output values
- Performance metrics
Use clear, searchable log messages.
```

### Create Reproduction Test
```
Create a minimal test case that reproduces this bug:
[bug description]
Include:
- Setup code
- Steps to reproduce
- Expected vs actual behavior
```

### Performance Analysis
```
Analyze this code for performance issues and suggest optimizations:
- Identify bottlenecks
- Suggest algorithmic improvements
- Recommend caching strategies
- Point out unnecessary operations
```

---

## Strategy & Planning Prompts

### Break Down Task
```
Break down this task into small, manageable subtasks:
[main task description]
For each subtask provide:
- Clear objective
- Estimated complexity
- Dependencies
- Success criteria
```

### Create Implementation Plan
```
Create a step-by-step implementation plan for [feature] that:
- Prioritizes quick wins
- Minimizes risk
- Allows for iterative testing
- Identifies potential blockers
```

### Compare Approaches
```
Compare different approaches for [problem]:
Approach 1: [option 1]
Approach 2: [option 2]
Approach 3: [option 3]
For each, analyze:
- Pros and cons
- Complexity
- Maintainability
- Performance implications
Recommend the best option with reasoning.
```

### Technical Decision Document
```
Create a technical decision document for [decision]:
- Problem statement
- Considered options
- Evaluation criteria
- Chosen solution and why
- Implementation notes
- Risks and mitigations
```

---

## QA & Testing Prompts

### Generate Unit Tests
```
Generate comprehensive unit tests for this function/class:
[code]
Include tests for:
- Happy path scenarios
- Edge cases
- Error conditions
- Boundary values
Use clear test names that describe what's being tested.
```

### Create Test Plan
```
Create a test plan for [feature] covering:
- Unit tests needed
- Integration test scenarios
- Manual testing checklist
- Performance/load testing considerations
- Security testing points
```

### Review Test Coverage
```
Review test coverage for this module and identify:
- Untested code paths
- Missing edge cases
- Gaps in error handling tests
- Suggestions for additional tests
```

### Generate Test Data
```
Generate realistic test data for [scenario] including:
- Valid inputs
- Invalid inputs
- Edge cases
- Large-scale data sets
Format: [specify format]
```

---

## Workflow Optimization Prompts

### Create Checklist
```
Create a checklist for [workflow/process] that:
- Lists all required steps
- Includes verification points
- Notes optional vs required items
- Provides links to resources
```

### Automate Repetitive Task
```
Suggest automation for this repetitive task:
[task description]
Include:
- Script/tool recommendations
- Implementation approach
- Time savings estimate
```

### Code Review Checklist
```
Generate a code review checklist for [type of change]:
- Code quality checks
- Security considerations
- Performance impacts
- Documentation updates
- Test coverage
- Breaking changes
```

### Git Commit Message Template
```
Suggest a clear git commit message for these changes:
[summary of changes]
Format:
- Concise subject line
- Detailed body if needed
- References to issues/tickets
```

---

## ADHD-Specific Tips

### Focus Mode Prompt
```
I'm starting a [time period] focus session on [task].
Help me:
1. Break it into [time]-minute chunks
2. Identify what to do first
3. List what I can skip for now
4. Set clear stopping points
```

### Context Recovery
```
I'm returning to [project/task] after a break.
Help me quickly understand:
- What I was working on
- What I completed
- What's left to do
- Where to start next
```

### Scope Management
```
I'm getting sidetracked. Help me:
- Identify scope creep
- Separate must-have from nice-to-have
- Create a "later" list for good ideas
- Refocus on the core goal: [goal]
```

### Quick Wins List
```
List quick wins I can accomplish in the next [time period] for [project]:
- Must be completable
- Should provide immediate value
- Can build momentum
- Low risk of complications
```

---

## Using This Library

### Best Practices
1. **Start Specific**: Include relevant context and constraints in your prompts
2. **Iterate**: Refine prompts based on Copilot's responses
3. **Save Custom Prompts**: Add your own successful prompts to this library
4. **Combine Prompts**: Mix and match sections from different prompts
5. **Use Examples**: Provide examples of desired output format

### Quick Access
- Bookmark this file for quick reference
- Use Ctrl+F / Cmd+F to search for specific prompt types
- Copy prompt templates and fill in the brackets
- Customize prompts to match your project's style

### Contributing
Found a helpful prompt? Add it to this library! Include:
- Clear category
- Descriptive name
- Prompt template
- Optional: Example usage or output

---

## Additional Resources
- [COPILOT_ONBOARDING.md](./COPILOT_ONBOARDING.md) - Get started with Copilot
- [PULL_REQUEST_TEMPLATE.md](./.github/PULL_REQUEST_TEMPLATE.md) - PR workflow
- [.copilot/config.yaml](./.copilot/config.yaml) - Copilot configuration

---

**Remember**: These are starting points. Adapt them to your needs, workflow, and focus level. The best prompt is one that gets you unstuck and moving forward! 🚀
