---
title: Custom Configuration - Complete Guide
description: راهنمای کامل پیکربندی سفارشی Zoo Code شامل Modes, Rules, Skills و Slash Commands
version: 1.0.0
last_updated: 2026-08-11
---

# Custom Configuration - Complete Guide

## 📋 Overview

این فولدر شامل 4 مستند جامع و کامل برای پیکربندی سفارشی Zoo Code است. هر فایل **خودمحور (self-contained)** بوده و با کپی و انتقال به محیط دیگر قابل استفاده است.

---

## 📁 فایل‌ها

### 1. [MODES-COMPLETE.md](MODES-COMPLETE.md)
راهنمای کامل ایجاد و مدیریت **حالت‌های سفارشی**

**شامل:**
- ✅ ساختار فولدر
- ✅ قوانین نامگذاری
- ✅ تمام properties (slug, name, description, roleDefinition, groups, whenToUse, fileRegex)
- ✅ 4 گروه ابزار با جزئیات
- ✅ جدول دسترسی کامل
- ✅ Global vs Project
- ✅ 4 مثال کامل
- ✅ بهترین تمرین‌ها
- ✅ عیب‌یابی

---

### 2. [RULES-COMPLETE.md](RULES-COMPLETE.md)
راهنمای کامل ایجاد و مدیریت **قوانین سفارشی**

**شامل:**
- ✅ ساختار فولدر
- ✅ قوانین نامگذاری
- ✅ فرمت فایل
- ✅ نحوه عملکرد
- ✅ تأثیر بر ابزارها
- ✅ Global vs Project vs Mode
- ✅ 5 مثال کامل
- ✅ بهترین تمرین‌ها
- ✅ عیب‌یابی

---

### 3. [SKILLS-COMPLETE.md](SKILLS-COMPLETE.md)
راهنمای کامل ایجاد و مدیریت **مهارت‌ها**

**شامل:**
- ✅ ساختار فولدر
- ✅ قوانین نامگذاری
- ✅ فرمت SKILL.md
- ✅ تمام properties (name, description, author, version, tags)
- ✅ نحوه عملکرد
- ✅ Global vs Project vs Mode
- ✅ 4 مثال کامل
- ✅ فایل‌های bundled
- ✅ بهترین تمرین‌ها
- ✅ عیب‌یابی

---

### 4. [SLASH-COMMANDS-COMPLETE.md](SLASH-COMMANDS-COMPLETE.md)
راهنمای کامل ایجاد و مدیریت **دستورات اسلشی**

**شامل:**
- ✅ ساختار فولدر
- ✅ قوانین نامگذاری
- ✅ فرمت فایل
- ✅ تمام properties (title, description, scope)
- ✅ نحوه عملکرد
- ✅ Global vs Project
- ✅ 6 مثال کامل
- ✅ بهترین تمرین‌ها
- ✅ عیب‌یابی

---

## 🎯 مقایسه سریع

| Feature | Modes | Rules | Skills | Slash Commands |
|---------|-------|-------|--------|----------------|
| **Control Tools** | ✅ Yes | ❌ No | ❌ No | ❌ No |
| **File Format** | YAML | Markdown | SKILL.md | Markdown |
| **Scope** | Global/Project | Global/Project/Mode | Global/Project/Mode | Global/Project |
| **Loading** | Always | Always | On-demand | On invocation |
| **Mandatory** | ✅ Yes | ❌ No | ❌ No | ❌ No |

---

## 📊 Tool Access

### Modes
```yaml
groups:
  - read      # ✅ read_file, list_files, search_files, codebase_search, read_command_output
  - edit      # ✅ write_to_file, apply_diff, apply_patch, edit, edit_file, search_replace
  - command   # ✅ execute_command, run_slash_command
  - mcp       # ✅ use_mcp_tool, access_mcp_resource
```

### Rules
- ❌ No direct tool access
- ✅ Guides behavior

### Skills
- ❌ No direct tool access
- ✅ Executes via other tools

### Slash Commands
- ❌ No direct tool access
- ✅ Executes via other tools

---

## 📁 Folder Structure

```
~/.roo/                              # Global Settings
├── custom_modes.yaml                # Modes
├── rules/                           # Rules
│   ├── style.md
│   └── security.md
├── rules-code/                      # Rules (Mode-Specific)
│   └── react.md
├── skills/                          # Skills
│   └── create-component/
│       └── SKILL.md
├── skills-code/                     # Skills (Mode-Specific)
│   └── react-patterns/
│       └── SKILL.md
└── commands/                        # Slash Commands
    ├── deploy.md
    └── test.md

project-root/                        # Project Settings
├── .roomodes                        # Modes
├── .roorules                        # Rules
├── .roo/
│   ├── rules/                       # Rules
│   │   └── conventions.md
│   ├── rules-architect/             # Rules (Mode-Specific)
│   │   └── design.md
│   ├── skills/                      # Skills
│   │   └── database-migration/
│   │       └── SKILL.md
│   ├── skills-debug/                # Skills (Mode-Specific)
│   │   └── error-tracking/
│   │       └── SKILL.md
│   └── commands/                    # Slash Commands
│       ├── migrate.md
│       └── seed.md
```

---

## 🔄 Loading Priority

### Modes
```
Project (.roomodes)
    ↓
Global (~/.roo/custom_modes.yaml)
    ↓
Built-in (Code, Ask, etc.)
```

### Rules
```
Project Mode (.roo/rules-{mode}/)
    ↓
Project (.roo/rules/ or .roorules)
    ↓
Global Mode (~/.roo/rules-{mode}/)
    ↓
Global (~/.roo/rules/)
    ↓
Legacy (AGENTS.md)
```

### Skills
```
Project Mode (.roo/skills-{mode}/)
    ↓
Project (.roo/skills/)
    ↓
Global Mode (~/.roo/skills-{mode}/)
    ↓
Global (~/.roo/skills/)
```

### Slash Commands
```
Project (.roo/commands/)
    ↓
Global (~/.roo/commands/)
    ↓
Built-in (/init)
```

---

## 🎯 When to Use What

### Use Modes When:
- ✅ Need **direct tool control**
- ✅ Creating **operational states**
- ✅ Need **file restrictions**
- ✅ Defining **AI behavior**

**Example:**
```yaml
# Code Reviewer - Read Only
groups:
  - read
  - mcp
```

---

### Use Rules When:
- ✅ Need **general guidance**
- ✅ Have **organizational standards**
- ✅ Want to **guide behavior** (not control)
- ✅ Need **non-mandatory rules**

**Example:**
```markdown
## Style Guide
- Use TypeScript
- Follow Airbnb style
```

---

### Use Skills When:
- ✅ Have **specialized tasks**
- ✅ Need **complex instructions**
- ✅ Want **on-demand loading**
- ✅ Need **bundled files**

**Example:**
```markdown
---
name: create-component
---
# Create React Component
## Steps
1. ...
```

---

### Use Slash Commands When:
- ✅ Need **simple automation**
- ✅ Want **/command execution**
- ✅ Need **variable arguments**
- ✅ Have **repetitive tasks**

**Example:**
```markdown
---
title: Deploy
---
# Deploy
## Steps
1. npm test
2. npm run deploy
```

---

## 🚀 Quick Start

### Step 1: Create a Mode
```yaml
# .roomodes
customModes:
  - slug: my-mode
    name: 🎯 My Mode
    description: My custom mode
    roleDefinition: You are...
    groups:
      - read
      - edit
```

### Step 2: Add Rules
```markdown
# .roo/rules/style.md
## Style Guide
- Use TypeScript
- Follow conventions
```

### Step 3: Create a Skill
```markdown
# .roo/skills/my-skill/SKILL.md
---
name: my-skill
description: My custom skill
---
# My Skill
## Steps
1. ...
```

### Step 4: Add a Slash Command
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

## 📚 Usage Examples

### Example 1: Complete Setup
```yaml
# .roomodes
customModes:
  - slug: code-reviewer
    name: 🔍 Code Reviewer
    description: Senior code reviewer
    roleDefinition: You are...
    groups:
      - read
      - mcp
    whenToUse: Use for review...
    fileRegex: "^(src)/.*\\.ts$"
```

```markdown
# .roo/rules/security.md
## Security Rules
1. Never hardcode secrets
2. Validate inputs
```

```markdown
# .roo/skills/review-checklist/SKILL.md
---
name: review-checklist
description: Code review checklist
---
# Review Checklist
## Steps
1. Check security
2. Check performance
```

```markdown
# .roo/commands/review.md
---
title: Code Review
---
# Code Review
## Steps
1. Run tests
2. Check code
```

---

### Example 2: Mode + Rules + Skills
```
1. User: Selects "code-reviewer" mode
2. Zoo Code: Activates mode (read + mcp only)
3. Zoo Code: Loads security rules
4. User: /review src/api/user.ts
5. Zoo Code: Executes review skill
6. Zoo Code: Provides feedback (following rules)
```

---

## ⚠️ Important Notes

### 1. Modes vs Others
- **Modes:** Direct tool control (mandatory)
- **Rules/Skills/Commands:** Indirect guidance (non-mandatory)

### 2. Scope Matters
- **Global:** Personal, across all projects
- **Project:** Team, version controlled
- **Mode-Specific:** Specialized per mode

### 3. Priority Override
- Higher priority completely overrides lower
- No merging - complete replacement

### 4. Version Control
- ✅ Project files: Add to git
- ❌ Global files: Keep personal

---

## 🔧 Troubleshooting

### Quick Fixes
1. **Not loading:** Check file location and name
2. **Not working:** Verify syntax and format
3. **Conflict:** Check loading priority
4. **Wrong behavior:** Review configuration

### Common Issues
1. **Mode not appearing:** Invalid slug format
2. **Rules not applied:** Wrong file location
3. **Skill not found:** Name mismatch
4. **Command not executing:** Missing tools

---

## 📖 Further Reading

- [Zoo Code Documentation](https://zoo.code/docs)
- [MCP Integration](../features/integration/mcp-overview.md)
- [Tool Use Overview](../features/advanced-usage/available-tools/tool-use-overview.md)

---

## 📝 Changelog

### Version 1.0.0 (2026-08-11)
- ✅ Initial release
- ✅ Complete documentation for Modes, Rules, Skills, Slash Commands
- ✅ Examples and best practices
- ✅ Troubleshooting guides

---

*Last Updated: 2026-08-11*
