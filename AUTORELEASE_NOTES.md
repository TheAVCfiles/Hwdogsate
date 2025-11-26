# Auto-Release Notes Template

<!-- 
This template is used for generating automated release notes.
Use GitHub Copilot to help fill in the sections!
-->

## Release: [Version Number] - [Release Name]

**Release Date:** [YYYY-MM-DD]

**Release Type:** Major | Minor | Patch | Hotfix

---

## 🎯 Highlights

<!-- 
Top 3-5 most important changes in this release.
Prompt: "Summarize the top 5 most impactful changes in this release based on the commits/PRs"
-->

- **[Feature/Fix Name]:** Brief description of what it does and why it matters
- **[Feature/Fix Name]:** Brief description of what it does and why it matters
- **[Feature/Fix Name]:** Brief description of what it does and why it matters

---

## ✨ New Features

<!-- 
List all new features added in this release.
Prompt: "List all new features added in PRs for this release"
-->

### [Feature Category]
- **[Feature Name]** (#PR_NUMBER)
  - Description: What the feature does
  - Use case: Why users would want this
  - Documentation: Link to docs if available

### [Feature Category]
- **[Feature Name]** (#PR_NUMBER)
  - Description: What the feature does
  - Use case: Why users would want this
  - Documentation: Link to docs if available

---

## 🐛 Bug Fixes

<!-- 
List all bugs fixed in this release.
Prompt: "List all bug fixes from PRs in this release with descriptions"
-->

- **[Bug Description]** (#PR_NUMBER) - Fixed [specific issue] that caused [impact]
- **[Bug Description]** (#PR_NUMBER) - Resolved [problem] affecting [component/users]
- **[Bug Description]** (#PR_NUMBER) - Corrected [issue] in [area]

---

## 🔧 Improvements

<!-- 
Performance, refactoring, and other improvements.
Prompt: "List all performance improvements and refactoring changes"
-->

### Performance
- **[Improvement]** (#PR_NUMBER) - [What was improved and expected impact]

### Developer Experience
- **[Improvement]** (#PR_NUMBER) - [How this makes development easier/better]

### Code Quality
- **[Improvement]** (#PR_NUMBER) - [Refactoring or cleanup performed]

---

## 📝 Documentation

<!-- 
Documentation additions and updates.
Prompt: "List all documentation changes in this release"
-->

- **[Doc Update]** (#PR_NUMBER) - [What was added/updated]
- **[Doc Update]** (#PR_NUMBER) - [What was added/updated]

---

## 💥 Breaking Changes

<!-- 
IMPORTANT: List any breaking changes that require user action.
If none, remove this section.
-->

### [Breaking Change Name] (#PR_NUMBER)
- **What changed:** Description of the breaking change
- **Why:** Reason for the change
- **Migration:** Step-by-step guide to adapt to the change
- **Impact:** Who/what is affected

---

## 🔒 Security

<!-- 
Security fixes and improvements.
If none, remove this section.
-->

- **[Security Fix]** (#PR_NUMBER) - [Description without revealing vulnerability details]
- **Dependency Updates** - Updated [dependencies] to address security advisories

---

## 📦 Dependencies

<!-- 
Dependency updates (major ones only).
Prompt: "List major dependency updates in this release"
-->

### Updated
- `package-name`: `old-version` → `new-version` - [Reason if notable]

### Added
- `package-name`: `version` - [Purpose]

### Removed
- `package-name` - [Reason for removal]

---

## 🎓 Getting Started & Onboarding

<!-- 
Links to help new and existing users get up to speed.
This is especially helpful for ADHD creators to quickly find what they need.
-->

### For New Users
- **Quick Start:** [Link to quickstart guide]
- **Installation:** [Link to installation docs]
- **First Steps:** [Link to beginner tutorial]

### For Contributors
- **Copilot Onboarding:** [COPILOT_ONBOARDING.md](./COPILOT_ONBOARDING.md)
- **Prompt Library:** [ADHD_Copilot_Prompt_Library.md](./ADHD_Copilot_Prompt_Library.md)
- **Contribution Guide:** [Link to CONTRIBUTING.md]

### For Existing Users
- **Migration Guide:** [Link if breaking changes]
- **What's Changed:** See [changelog](./CHANGELOG.md) for details
- **Upgrade Guide:** [Link to upgrade instructions]

---

## 🔗 Links

- **Full Changelog:** [GitHub Compare Link]
- **Release Assets:** [Link to release downloads]
- **Documentation:** [Link to docs]
- **Issues Closed:** [Link to milestone or project board]

---

## 👥 Contributors

<!-- 
Acknowledge everyone who contributed to this release.
Prompt: "List all contributors to this release with their GitHub handles"
-->

Thank you to all contributors who made this release possible! 🎉

@contributor1, @contributor2, @contributor3, ...

**First-time contributors:**
- @newcontributor1
- @newcontributor2

---

## 📊 Statistics

<!-- 
Optional: Include release metrics.
Prompt: "Calculate statistics for this release: commits, PRs, contributors, files changed"
-->

- **Commits:** X
- **Pull Requests Merged:** X
- **Contributors:** X
- **Files Changed:** X
- **Lines Added:** X
- **Lines Removed:** X

---

## 🗓️ What's Next

<!-- 
Preview of upcoming work.
Helps ADHD users see the roadmap and stay engaged.
-->

Looking ahead to the next release:
- [Planned Feature 1]
- [Planned Feature 2]
- [Planned Feature 3]

See our [roadmap](./ROADMAP.md) or [project board](link) for more details.

---

## 🐛 Known Issues

<!-- 
List any known issues in this release.
If none, remove this section.
-->

- **[Issue Description]** (#ISSUE_NUMBER) - [Workaround if available]
- **[Issue Description]** (#ISSUE_NUMBER) - [Expected fix timeline]

---

## 💬 Feedback

We'd love to hear from you!

- **Bug reports:** [Link to issue tracker]
- **Feature requests:** [Link to discussions/issues]
- **Questions:** [Link to Discord/discussions]
- **General feedback:** [Contact method]

---

## 🤖 Generated with Copilot

<!-- 
This section tracks which parts were AI-assisted.
Helps improve the release notes process over time.
-->

Copilot-assisted sections:
- [ ] Highlights summary
- [ ] Feature descriptions
- [ ] Bug fix descriptions
- [ ] Contributor list
- [ ] Statistics

---

<!-- 
🧠 ADHD-Friendly Release Notes Tips:

1. **Use Copilot to generate first draft:**
   - "Generate release notes from commits since [last-release-tag]"
   - "Summarize all merged PRs with labels: feature, bugfix, enhancement"

2. **Keep it scannable:**
   - Use clear headings
   - Bullet points over paragraphs
   - Highlight what matters most

3. **Link everything:**
   - Link to PRs, issues, docs
   - Provide context without requiring memory

4. **Template sections help:**
   - Reduces decision fatigue
   - Ensures nothing is forgotten
   - Easy to fill in incrementally

5. **Onboarding links are key:**
   - New users can jump right in
   - Existing users find migration info quickly
   - Contributors know where to start

Need help? Check:
- [Copilot Onboarding](./COPILOT_ONBOARDING.md)
- [Prompt Library - Documentation Section](./ADHD_Copilot_Prompt_Library.md#documentation-prompts)
-->
