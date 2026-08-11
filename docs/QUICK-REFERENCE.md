---
title: Quick Reference Card
description: کارت مرجع سریع برای Modes, Rules, Skills و Slash Commands
version: 1.0.0
last_updated: 2026-08-11
---

# Quick Reference Card (کارت مرجع سریع)

## 🎯 Modes (حالت‌ها)

### File Structure
```yaml
# فایل: .roomodes (Project) یا ~/.roo/custom_modes.yaml (Global)
customModes:
  - slug: {kebab-case}          # Required
    name: {Display Name}        # Required
    description: {Description}  # Required
    roleDefinition: |-
      {Role definition}         # Required
    groups:                      # Required
      - read
      - edit
      - command
      - mcp
    whenToUse: |-
      {When to use}             # Optional
    customInstructions: |-
      {Instructions}            # Optional
    fileRegex: {regex}          # Optional
```

### File Locations
```
Global: ~/.roo/custom_modes.yaml
Project: .roomodes
```

### Tool Groups
```
read      → read_file, list_files, search_files, codebase_search, read_command_output
edit      → write_to_file, apply_diff, apply_patch, edit, edit_file, search_replace
command   → execute_command, run_slash_command
mcp       → use_mcp_tool, access_mcp_resource
```

### Priority
```
Project > Global > Built-in
```

---

## 📜 Rules (قوانین)

### File Structure
```markdown
# فایل: .roo/rules/{name}.md (Project) یا ~/.roo/rules/{name}.md (Global)

# Rule Title

## Section 1
- Rule 1
- Rule 2

## Section 2
- Rule 3
- Rule 4
```

### File Locations
```
Global: ~/.roo/rules/{name}.md
Global Mode: ~/.roo/rules-{mode}/{name}.md
Project: .roo/rules/{name}.md
Project Mode: .roo/rules-{mode}/{name}.md
Legacy: AGENTS.md
```

### Priority
```
Project Mode > Project > Global Mode > Global > Legacy
```

---

## 🛠️ Skills (مهارت‌ها)

### File Structure
```markdown
# فایل: .roo/skills/{name}/SKILL.md (Project) یا ~/.roo/skills/{name}/SKILL.md (Global)

---
name: {skill-name}           # Required, kebab-case
description: {description}   # Required
author: {name}              # Optional
version: {version}          # Optional
tags: [tag1, tag2]          # Optional
---

# Skill Title

## Overview
{Description}

## Steps
1. {Step 1}
2. {Step 2}

## Notes
- {Note 1}
- {Note 2}
```

### File Locations
```
Global: ~/.roo/skills/{name}/SKILL.md
Global Mode: ~/.roo/skills-{mode}/{name}/SKILL.md
Project: .roo/skills/{name}/SKILL.md
Project Mode: .roo/skills-{mode}/{name}/SKILL.md
```

### Priority
```
Project Mode > Project > Global Mode > Global
```

---

## ⚡ Slash Commands (دستورات اسلشی)

### File Structure
```markdown
# فایل: .roo/commands/{name}.md (Project) یا ~/.roo/commands/{name}.md (Global)

---
title: {Title}           # Optional
description: {Desc}      # Optional
---

# Command Title

## Overview
{Description}

## Steps
1. {Step 1}
2. {Step 2}

## Notes
- {Note 1}
```

### File Locations
```
Global: ~/.roo/commands/{name}.md
Project: .roo/commands/{name}.md
```

### Priority
```
Project > Global > Built-in
```

### Usage
```
/command-name
/command-name arg1 arg2
```

---

## 📊 Comparison Table

| Feature | Modes | Rules | Skills | Slash Commands |
|---------|-------|-------|--------|----------------|
| **File** | `.roomodes` | `.roo/rules/` | `.roo/skills/` | `.roo/commands/` |
| **Format** | YAML | Markdown | SKILL.md | Markdown |
| **Tools** | ✅ Full | ❌ None | ❌ None | ❌ None |
| **Scope** | Global/Project | G/P/Mode | G/P/Mode | Global/Project |
| **Load** | Always | Always | On-demand | On invocation |
| **Mandatory** | ✅ Yes | ❌ No | ❌ No | ❌ No |

---

## 🔄 How They Work Together

### Example Workflow
```
1. User: Selects "code-reviewer" mode
2. Zoo Code: Activates mode (read + mcp only)
3. Zoo Code: Loads security rules
4. User: /review src/api/user.ts
5. Zoo Code: Executes review skill
6. Zoo Code: Provides feedback (following rules)
```

---

## 🎯 Decision Matrix

| Need | Use |
|------|-----|
| Control tools directly | **Modes** |
| Guide behavior | **Rules** |
| Specialized tasks | **Skills** |
| Simple automation | **Slash Commands** |

---

## 📁 Folder Structure

```
~/.roo/
├── custom_modes.yaml      # Modes
├── rules/                 # Rules
├── rules-code/            # Rules (Mode)
├── skills/                # Skills
├── skills-code/           # Skills (Mode)
└── commands/              # Slash Commands

project-root/
├── .roomodes              # Modes
├── .roorules              # Rules
├── .roo/
│   ├── rules/             # Rules
│   ├── rules-code/        # Rules (Mode)
│   ├── skills/            # Skills
│   ├── skills-code/       # Skills (Mode)
│   └── commands/          # Slash Commands
```

---

## ⚠️ Key Points

### Modes
- ✅ Control tools directly
- ✅ Mandatory
- ✅ fileRegex for restrictions

### Rules
- ❌ No tool control
- ❌ Non-mandatory
- ✅ Guide behavior

### Skills
- ❌ No tool control
- ❌ Non-mandatory
- ✅ On-demand loading

### Slash Commands
- ❌ No tool control
- ❌ Non-mandatory
- ✅ /command execution

---

## 🚀 Quick Commands

### Create Mode
```yaml
# .roomodes
customModes:
  - slug: my-mode
    name: 🎯 My Mode
    description: My mode
    roleDefinition: You are...
    groups:
      - read
      - edit
```

### Create Rule
```markdown
# .roo/rules/style.md
## Style Guide
- Use TypeScript
- Follow conventions
```

### Create Skill
```markdown
# .roo/skills/my-skill/SKILL.md
---
name: my-skill
description: My skill
---
# My Skill
## Steps
1. ...
```

### Create Command
```markdown
# .roo/commands/my-command.md
---
title: My Command
---
# My Command
## Steps
1. ...
```

---

## 📚 Full Documentation

- [Modes Complete Guide](MODES-COMPLETE.md)
- [Rules Complete Guide](RULES-COMPLETE.md)
- [Skills Complete Guide](SKILLS-COMPLETE.md)
- [Slash Commands Complete Guide](SLASH-COMMANDS-COMPLETE.md)

---

*Last Updated: 2026-08-11*
