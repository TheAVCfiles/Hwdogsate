# Copilot Onboarding for ADHD Creators

Welcome! This guide helps ADHD creators leverage GitHub Copilot and AI-assisted workflows to maximize productivity while working with minimal cognitive overhead.

## Table of Contents
- [Quick Start](#quick-start)
- [Understanding Copilot](#understanding-copilot)
- [ADHD-Friendly Workflow](#adhd-friendly-workflow)
- [Essential Copilot Features](#essential-copilot-features)
- [Using the Prompt Library](#using-the-prompt-library)
- [Daily Workflow Tips](#daily-workflow-tips)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

### Prerequisites
- [ ] GitHub Copilot subscription (individual, business, or enterprise)
- [ ] IDE with Copilot extension installed (VS Code, Visual Studio, JetBrains, Neovim, etc.)
- [ ] Access to this repository

### 5-Minute Setup
1. **Install Copilot Extension**
   - VS Code: Install "GitHub Copilot" and "GitHub Copilot Chat" extensions
   - Other IDEs: Follow [official docs](https://docs.github.com/en/copilot/using-github-copilot/getting-started-with-github-copilot)

2. **Authenticate**
   - Open IDE and sign in to GitHub when prompted
   - Verify Copilot icon shows in status bar

3. **Test It**
   - Open any code file
   - Start typing a comment like `// function to add two numbers`
   - Press Enter and see Copilot suggest code
   - Press Tab to accept suggestions

4. **Bookmark Key Files**
   - [ADHD_Copilot_Prompt_Library.md](./ADHD_Copilot_Prompt_Library.md) - Your prompt reference
   - [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md) - PR workflow

✅ **You're ready to go!** Continue reading to level up your workflow.

---

## Understanding Copilot

### What Copilot Does
- **Autocompletes code** as you type (like smart autocomplete)
- **Generates functions** from comments or function signatures
- **Answers questions** about code via Copilot Chat
- **Explains code** in natural language
- **Suggests tests, docs, and refactors**
- **Helps debug** by analyzing errors

### What Makes It ADHD-Friendly
- ✅ **Reduces decision fatigue**: Suggests approaches when you're stuck
- ✅ **Maintains momentum**: Autocompletes boilerplate so you stay in flow
- ✅ **Externalizes memory**: Remembers patterns and conventions
- ✅ **Lowers start-up costs**: Generates scaffolding to overcome activation energy
- ✅ **Provides structure**: Templates and patterns reduce blank-page paralysis
- ✅ **Instant feedback**: Quick validation of ideas without context switching

### Important Mindsets
1. **Copilot is a pair programmer**, not a replacement for thinking
2. **Iterate**: First suggestion isn't always perfect - refine your prompts
3. **Stay in control**: Review and modify suggestions
4. **Learn patterns**: Notice what prompts work well and reuse them

---

## ADHD-Friendly Workflow

### The 4-Phase Approach

#### 1. **Plan Phase** (5-10 minutes)
Use Copilot Chat to break down work:
```
Break this task into 5 small steps: [describe task]
Identify quick wins I can complete in 15-minute chunks.
```

**Output**: Checklist of concrete, manageable tasks

#### 2. **Build Phase** (focused time blocks)
Work in 25-40 minute sprints:
- Start with easiest/most interesting task
- Use inline suggestions for momentum
- Let Copilot handle boilerplate
- Take breaks between tasks

**Pro tip**: Use [Focus Mode Prompts](./ADHD_Copilot_Prompt_Library.md#focus-mode-prompt)

#### 3. **Review Phase** (5-15 minutes)
Quick validation:
```
Review this code for:
- Obvious bugs
- Missing error handling
- Unclear variable names
```

Run tests/linters, fix critical issues only

#### 4. **Document Phase** (5-10 minutes)
Use Copilot to generate:
- Commit messages
- PR descriptions
- Quick inline comments

**Use**: [PR Template](.github/PULL_REQUEST_TEMPLATE.md) for structure

---

## Essential Copilot Features

### 1. Inline Suggestions (Ghost Text)
**What**: Copilot suggests code as you type
**How**: 
- Write a comment or start typing
- Copilot shows greyed-out suggestion
- **Tab** to accept | **Esc** to reject
- **Alt+[** / **Alt+]** to cycle through alternatives

**ADHD Tip**: Accept suggestions liberally to maintain flow. Refine later.

### 2. Copilot Chat
**What**: Conversational AI assistant in your IDE
**How**: 
- Open Chat panel (icon in sidebar)
- Ask questions in natural language
- Get code, explanations, or guidance

**Best Uses**:
- "Explain what this function does"
- "How do I test this?"
- "Suggest error handling for this code"
- "Create a README section for this feature"

**ADHD Tip**: Use chat when stuck. Even vague questions help get unstuck.

### 3. Slash Commands
Quick shortcuts in Copilot Chat:

| Command | Purpose | Example |
|---------|---------|---------|
| `/explain` | Explain selected code | `/explain` (with code selected) |
| `/fix` | Suggest fixes for problems | `/fix` (with error or buggy code) |
| `/tests` | Generate unit tests | `/tests` (with function selected) |
| `/doc` | Generate documentation | `/doc` (with code selected) |
| `/simplify` | Refactor for clarity | `/simplify` (with complex code) |

**ADHD Tip**: These reduce decision-making. Use them frequently!

### 4. Context Variables
Reference specific context in chat:

- `#file` - Reference specific files
- `#selection` - Current selection
- `#codebase` - Search entire codebase
- `#git` - Git history and diffs

**Example**:
```
#file:config.yaml How do I add a new environment variable?
```

---

## Using the Prompt Library

### Quick Reference
The [ADHD_Copilot_Prompt_Library.md](./ADHD_Copilot_Prompt_Library.md) contains pre-written prompts for:
- Coding tasks
- Documentation
- Debugging
- Planning
- Testing
- ADHD-specific workflows

### How to Use It
1. **Browse by category** when starting a new task
2. **Search (Ctrl+F)** for specific needs
3. **Copy prompt templates** and fill in your details
4. **Customize** to fit your project's style
5. **Add your own** successful prompts

### Example Workflow
**Task**: Add error handling to a function

1. Open Prompt Library
2. Find "Add Error Handling" under Coding Prompts
3. Copy prompt template:
   ```
   Add comprehensive error handling to this code with:
   - Try-catch blocks
   - Meaningful error messages
   - Fallback behavior
   ```
4. Paste in Copilot Chat with your code selected
5. Review and apply suggestions

---

## Daily Workflow Tips

### Morning Routine (10 minutes)
1. Review yesterday's work (use git log)
2. Ask Copilot Chat: "What should I work on next?" with context
3. Pick 2-3 tasks for the day
4. Create a checklist

### During Coding
- **Stuck?** → Open Copilot Chat, describe the problem
- **Bored with boilerplate?** → Let Copilot autocomplete it
- **Forgot how to do X?** → Ask Copilot for an example
- **Need a break?** → Use [Quick Wins List prompt](./ADHD_Copilot_Prompt_Library.md#quick-wins-list)

### Before Breaks
Save your context:
```
// TODO: Next, implement [specific thing]
// Context: [what I was thinking]
// Tried: [what I already attempted]
```

Copilot uses these comments when you return!

### End of Day (5 minutes)
1. Commit work (even if incomplete)
2. Use Copilot to write commit message
3. Update task checklist
4. Leave a "context recovery" comment for tomorrow

---

## ADHD-Specific Strategies

### Overcoming Analysis Paralysis
**Symptom**: Can't decide how to start
**Solution**: 
```
Give me 3 simple approaches to [task], ranked by:
- Speed of implementation
- Simplicity
- Likelihood of success
```
Pick option 1. Start immediately.

### Managing Hyperfocus
**Symptom**: Going down rabbit holes, scope creep
**Solution**: Use [Scope Management prompt](./ADHD_Copilot_Prompt_Library.md#scope-management)
```
I'm getting sidetracked on [tangent]. Help me:
- Identify if this is scope creep
- Decide: do now vs. later
- Get back to core goal: [original goal]
```

### Context Switching Recovery
**Symptom**: Interrupted, lost your place
**Solution**: Use [Context Recovery prompt](./ADHD_Copilot_Prompt_Library.md#context-recovery)
```
I'm returning to [task] after interruption.
Looking at: [file/function]
Help me understand what I was doing and where to continue.
```

### Building Momentum
**Symptom**: Low motivation, can't get started
**Solution**:
1. Pick smallest possible task (even trivial)
2. Use Copilot to generate it (low effort)
3. Feel accomplishment
4. Ride the momentum to next task

**Pro tip**: [Quick Wins List](./ADHD_Copilot_Prompt_Library.md#quick-wins-list)

### Handling Rejection Sensitivity
**Symptom**: Anxious about code reviews, PRs
**Solution**:
- Use Copilot Chat to pre-review your code
- Use [PR Template](.github/PULL_REQUEST_TEMPLATE.md) for structure
- Add "Copilot Suggestions" section to PR
- Frame as "Copilot and I worked on this" (shared responsibility)

---

## Troubleshooting

### Copilot Not Suggesting Anything
- ✅ Check Copilot icon in status bar (should show as active)
- ✅ Verify file type is supported
- ✅ Try writing a more descriptive comment
- ✅ Check internet connection
- ✅ Restart IDE

### Suggestions Are Wrong/Unhelpful
- ✅ Be more specific in comments
- ✅ Provide example input/output
- ✅ Use Copilot Chat for complex tasks
- ✅ Cycle through alternatives (Alt+[ / Alt+])
- ✅ Reject and try different prompt

### Chat Not Understanding Context
- ✅ Use context variables (#file, #selection)
- ✅ Include relevant code in your question
- ✅ Break complex questions into smaller parts
- ✅ Rephrase question

### Copilot Slowing Down Work
- ✅ Disable during deep focus on complex logic
- ✅ Use selectively (boilerplate, tests, docs)
- ✅ Don't wait for perfect suggestions - keep moving
- ✅ Adjust settings (delay, number of suggestions)

---

## Advanced Tips

### Custom Snippets + Copilot
Create IDE snippets for common patterns. Copilot will:
- Learn from your snippets
- Suggest completions based on your patterns
- Maintain consistency

### Project Context Files
Create a `.copilot/` directory with:
- `patterns.md` - Coding patterns you use
- `conventions.md` - Naming, structure conventions
- `context.md` - Project-specific context

Reference these in chat: `#file:.copilot/patterns.md`

### Keyboard Shortcuts
Learn these for speed:
- **Ctrl+I / Cmd+I**: Open inline chat
- **Ctrl+Shift+I / Cmd+Shift+I**: Open chat sidebar
- **Tab**: Accept suggestion
- **Alt+[ / Alt+]**: Cycle suggestions
- **Esc**: Dismiss suggestion

---

## Next Steps

### Week 1 Goals
- [ ] Complete quick start setup
- [ ] Try 3 prompts from the Prompt Library
- [ ] Use Copilot Chat to explain existing code
- [ ] Generate one function using inline suggestions

### Week 2-4 Goals
- [ ] Use Copilot for an entire feature
- [ ] Create one PR using the PR template
- [ ] Add custom prompt to Prompt Library
- [ ] Experiment with slash commands

### Ongoing
- [ ] Share successful prompts with team
- [ ] Refine your workflow based on what works
- [ ] Help onboard other ADHD creators

---

## Resources

### Internal
- [ADHD_Copilot_Prompt_Library.md](./ADHD_Copilot_Prompt_Library.md)
- [PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md)
- [.copilot/config.yaml](.copilot/config.yaml)

### External
- [GitHub Copilot Docs](https://docs.github.com/en/copilot)
- [Copilot Chat Guide](https://docs.github.com/en/copilot/github-copilot-chat/using-github-copilot-chat)
- [Copilot Best Practices](https://github.blog/developer-skills/github/how-to-use-github-copilot-in-your-ide-tips-tricks-and-best-practices/)

---

## Feedback & Support

**Found this helpful?** Share it!

**Have questions?** Open an issue or discussion.

**Want to contribute?** Add your ADHD-friendly workflows and prompts!

---

**Remember**: Copilot is a tool to support your unique brain. Use it in ways that work for YOU. There's no "right way" - only what helps you be productive and feel good about your work. 🧠✨
