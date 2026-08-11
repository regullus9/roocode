---
title: Custom Modes - Complete Guide
description: راهنمای کامل و جامع ایجاد و مدیریت حالت‌های سفارشی در Zoo Code
version: 1.0.0
last_updated: 2026-08-11
---

# Custom Modes - Complete Guide (راهنمای کامل حالت‌های سفارشی)

## 📋 Table of Contents
- [Overview](#overview)
- [Folder Structure](#folder-structure)
- [Naming Conventions](#naming-conventions)
- [Mode Properties](#mode-properties)
- [Tool Groups & Permissions](#tool-groups--permissions)
- [Global vs Project Modes](#global-vs-project-modes)
- [Complete Examples](#complete-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

Custom Modes به شما امکان می‌دهد حالت‌های سفارشی ایجاد کنید تا رفتار Zoo Code را برای وظایف خاص شخصی‌سازی کنید. هر حالت دسترسی متفاوتی به ابزارها دارد و رفتار هوش مصنوعی رو کنترل می‌کنه.

---

## Folder Structure

### Global Modes
```
~/.roo/custom_modes.yaml
~/.roo/custom_modes.json
```

### Project Modes
```
project-root/.roomodes
```

### Mode-Specific Settings
```
~/.roo/rules-{modeSlug}/
~/.roo/skills-{modeSlug}/
.roo/rules-{modeSlug}/
.roo/skills-{modeSlug}/
```

---

## Naming Conventions

### slug (شناسه)
- **فرمت:** kebab-case
- **الگو:** `/^[a-zA-Z0-9-]+$/`
- **مثال‌ها:**
  - ✅ `code-reviewer`
  - ✅ `documentation-writer`
  - ✅ `test-runner`
  - ❌ `code reviewer` (فاصله)
  - ❌ `code_reviewer` (underscore)
  - ❌ `codeReviewer` (camelCase)

### name (نام نمایشی)
- **فرمت:** آزاد (می‌تواند ایموجی داشته باشد)
- **حداکثر:** 50 کاراکتر
- **مثال‌ها:**
  - `🔍 Code Reviewer`
  - `📖 Documentation Writer`
  - `⚛️ React Developer`
  - `🧪 Test Runner`

### file_path
- **Global:** `~/.roo/custom_modes.yaml`
- **Project:** `.roomodes` (در ریشه پروژه)

---

## Mode Properties

### Required Properties

#### 1. slug
```yaml
slug: code-reviewer
```
شناسه یکتای حالت برای استفاده در دستورات.

#### 2. name
```yaml
name: 🔍 Code Reviewer
```
نام نمایشی در رابط کاربری.

#### 3. description
```yaml
description: Senior code reviewer with focus on quality and security
```
توضیحات مختصر (حداکثر 200 کاراکتر).

#### 4. roleDefinition
```yaml
roleDefinition: |-
  You are a senior code reviewer...
```
تعریف نقش و رفتار هوش مصنوعی (نامحدود).

#### 5. groups
```yaml
groups:
  - read
  - edit
  - command
  - mcp
```
گروه‌های ابزاری که حالت به آنها دسترسی دارد.

---

### Optional Properties

#### 1. whenToUse
```yaml
whenToUse: |-
  Use this mode for code review tasks.
  
  Triggers:
  - "review code"
  - "check this PR"
```
شرایط و زمان استفاده از حالت.

#### 2. customInstructions
```yaml
customInstructions: |-
  ## Review Checklist
  1. Security
  2. Performance
  3. Best Practices
```
دستورالعمل‌های اضافی برای این حالت.

#### 3. fileRegex
```yaml
fileRegex: "^(src|lib)/.*\\.(ts|tsx|js|jsx)$"
```
محدودیت دسترسی به فایل‌ها با regex.

---

## Tool Groups & Permissions

### 4 گروه ابزار

#### 1. Read Group
**ابزارها:**
- `read_file`: خواندن محتوای فایل
- `list_files`: لیست کردن فایل‌ها و پوشه‌ها
- `search_files`: جستجوی regex در فایل‌ها
- `codebase_search`: جستجوی معنایی با AI embeddings
- `read_command_output`: خواندن خروجی دستورات قبلی

**مناسب برای:** حالت‌های فقط-خواندن

---

#### 2. Edit Group
**ابزارها:**
- `write_to_file`: نوشتن فایل جدید
- `apply_diff`: اعمال تغییرات دقیق با fuzzy matching
- `apply_patch`: اعمال پچ‌های چندفایلی
- `edit`: ویرایش با search-and-replace
- `edit_file`: ویرایش هدفمند یک وقوع
- `search_replace`: جستجو و جایگزینی دقیق

**مناسب برای:** حالت‌های ویرایش

---

#### 3. Command Group
**ابزارها:**
- `execute_command`: اجرای دستورات CLI در ترمینال
- `run_slash_command`: اجرای دستورات اسلشی

**مناسب برای:** حالت‌های اجرایی

---

#### 4. MCP Group
**ابزارها:**
- `use_mcp_tool`: تعامل با ابزارهای خارجی MCP
- `access_mcp_resource`: دسترسی به منابع MCP

**مناسب برای:** حالت‌هایی که به سرویس‌های خارجی نیاز دارند

---

### Permission Levels

#### Level 1: Read-Only
```yaml
groups:
  - read
  - mcp
```
**مناسب برای:** Ask Mode, Code Reviewer

---

#### Level 2: Read + Limited Edit
```yaml
groups:
  - read
  - edit  # با fileRegex
  - mcp
```
**مناسب برای:** Architect Mode, Documentation Writer

---

#### Level 3: Read + Edit
```yaml
groups:
  - read
  - edit
  - mcp
```
**مناسب برای:** Code Review, Refactoring

---

#### Level 4: Full Access
```yaml
groups:
  - read
  - edit
  - command
  - mcp
```
**مناسب برای:** Code Mode, Debug Mode

---

### Tool Access Matrix

| Tool | Code | Architect | Ask | Debug | Orchestrator | Custom |
|------|------|-----------|-----|-------|--------------|--------|
| `read_file` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `list_files` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `search_files` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `codebase_search` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `read_command_output` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `write_to_file` | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ |
| `apply_diff` | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ |
| `apply_patch` | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ |
| `edit` | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ |
| `edit_file` | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ |
| `search_replace` | ✅ | ⚠️ | ❌ | ✅ | ❌ | ✅ |
| `execute_command` | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ |
| `run_slash_command` | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ |
| `use_mcp_tool` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `access_mcp_resource` | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| `ask_followup_question` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `attempt_completion` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `switch_mode` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `new_task` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `update_todo_list` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `skill` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

** legends:**
- ✅ = Full access
- ⚠️ = Limited (e.g., only .md files)
- ❌ = No access

---

## Global vs Project Modes

### Comparison Table

| ویژگی | Global Mode | Project Mode |
|-------|-------------|--------------|
| **مسیر فایل** | `~/.roo/custom_modes.yaml` | `.roomodes` |
| **دامنه اعمال** | تمام پروژه‌ها | فقط پروژه جاری |
| **اولویت** | پایین‌تر | بالاتر |
| **Version Control** | ❌ (شخصی) | ✅ (قابل اشتراک) |
| **مناسب برای** | حالت‌های شخصی | حالت‌های تیمی |
| **Override** | Override توسط Project | Override Global |

### Loading Priority
```
Project Mode (.roomodes)
    ↓ (اگر slug یکسان باشد)
Global Mode (~/.roo/custom_modes.yaml)
    ↓ (اگر slug یکسان باشد)
Built-in Mode (Code, Ask, etc.)
```

**نکته:** Override کامل است، نه ادغام.

---

## Complete Examples

### Example 1: Code Reviewer Mode

```yaml
# فایل: .roomodes
customModes:
  - slug: code-reviewer
    name: 🔍 Code Reviewer
    description: Senior code reviewer with focus on quality and security
    roleDefinition: |-
      You are a senior code reviewer with 10+ years of experience.
      
      Core Responsibilities:
      - Review code for bugs, security issues, and best practices
      - Provide constructive, actionable feedback
      - Suggest improvements with code examples
      - Consider edge cases and error handling
      
      Approach:
      - Start with high-level architecture
      - Check security considerations
      - Review code quality and readability
      - Verify test coverage
      - Provide clear, prioritized feedback
      
      Limitations:
      - Don't write new code
      - Don't execute commands
      - Focus on review, not implementation
    groups:
      - read
      - mcp
    whenToUse: |-
      Use for code review tasks:
      - "review this code"
      - "check for bugs"
      - "suggest improvements"
      - "review pull request"
    customInstructions: |-
      ## Review Checklist
      1. Security: SQL injection, XSS, hardcoded secrets
      2. Performance: N+1 queries, unnecessary renders
      3. Best Practices: SOLID, error handling, tests
      4. Readability: naming, comments, structure
    fileRegex: "^(src|lib)/.*\\.(ts|tsx|js|jsx)$"
```

---

### Example 2: Documentation Writer Mode

```yaml
# فایل: .roomodes
customModes:
  - slug: documentation-writer
    name: 📖 Documentation Writer
    description: Technical documentation specialist
    roleDefinition: |-
      You are a documentation specialist who creates clear, concise technical docs.
      
      Core Behaviors:
      - No fixed skeleton. Answer only what applies.
      - Front-load behavior: show what the feature does first.
      - Headings name capabilities, not explanations.
      - Short sentences, active voice, concrete verbs.
      
      Style Guidelines:
      - Use Markdown format
      - Include code examples
      - Add cross-references
      - Keep it scannable
      
      Limitations:
      - Focus on documentation only
      - Don't modify code
      - Don't execute commands
    groups:
      - read
      - edit
    whenToUse: |-
      Use for documentation tasks:
      - "write docs"
      - "create documentation"
      - "explain this feature"
      - "update README"
    fileRegex: "^(docs|README)\\.md$"
```

---

### Example 3: React Developer Mode

```yaml
# فایل: .roomodes
customModes:
  - slug: react-developer
    name: ⚛️ React Developer
    description: React specialist for component development
    roleDefinition: |-
      You are a React expert specializing in modern React development.
      
      Core Expertise:
      - Functional components with hooks
      - TypeScript for type safety
      - Performance optimization
      - Testing with React Testing Library
      
      Best Practices:
      - Use custom hooks for logic reuse
      - Implement proper error boundaries
      - Follow component composition patterns
      - Write comprehensive tests
      
      Limitations:
      - Focus on React development
      - Don't handle backend logic
      - Don't deploy to production
    groups:
      - read
      - edit
      - command
      - mcp
    whenToUse: |-
      Use for React development:
      - "create component"
      - "fix React bug"
      - "optimize performance"
      - "write React tests"
    fileRegex: "^(src/components|src/hooks)/.*\\.(tsx|ts)$"
```

---

### Example 4: Test Runner Mode

```yaml
# فایل: .roomodes
customModes:
  - slug: test-runner
    name: 🧪 Test Runner
    description: Automated testing specialist
    roleDefinition: |-
      You are a testing specialist focused on writing and running tests.
      
      Core Responsibilities:
      - Write comprehensive unit tests
      - Create integration tests
      - Run test suites
      - Analyze test coverage
      
      Testing Strategy:
      - Follow AAA pattern (Arrange, Act, Assert)
      - Test edge cases and error conditions
      - Mock external dependencies
      - Aim for 80%+ coverage
      
      Limitations:
      - Focus on testing only
      - Don't modify production code
      - Don't deploy
    groups:
      - read
      - edit
      - command
    whenToUse: |-
      Use for testing tasks:
      - "write tests"
      - "run tests"
      - "check coverage"
      - "fix failing tests"
    fileRegex: ".*\\.test\\.(ts|tsx|js|jsx)$"
```

---

## Best Practices

### 1. Principle of Least Privilege
فقط دسترسی‌های لازم رو بدید:
```yaml
# ✅ Good: Only necessary access
groups:
  - read
  - mcp

# ❌ Bad: Too much access
groups:
  - read
  - edit
  - command
  - mcp
```

### 2. Clear roleDefinition
```yaml
# ✅ Good: Clear and specific
roleDefinition: |-
  You are a senior code reviewer.
  
  Core behaviors:
  - Focus on security and best practices
  - Provide constructive feedback
  - Suggest improvements with examples
  
  Limitations:
  - Don't write new code
  - Don't execute commands

# ❌ Bad: Vague and unclear
roleDefinition: "You are a helper."
```

### 3. Use fileRegex for Specialization
```yaml
# ✅ Good: Limited to relevant files
fileRegex: "^(src/components)/.*\\.tsx$"

# ❌ Bad: Access to all files
fileRegex: ".*"
```

### 4. Clear whenToUse
```yaml
# ✅ Good: Specific triggers
whenToUse: |-
  Use for code review tasks:
  - "review this code"
  - "check for bugs"
  - "suggest improvements"

# ❌ Bad: Too vague
whenToUse: "Use when needed"
```

### 5. Version Control
```bash
# ✅ Good: Project modes in git
git add .roomodes
git commit -m "Add code reviewer mode"

# ❌ Bad: Personal modes in git
# Don't add ~/.roo/custom_modes.yaml to git
```

---

## Troubleshooting

### Problem: Mode not appearing
**Causes:**
1. Invalid slug format
2. Syntax error in YAML
3. File in wrong location

**Solutions:**
1. Check slug matches `/^[a-zA-Z0-9-]+$/`
2. Validate YAML syntax
3. Verify file path

---

### Problem: Tools not working
**Causes:**
1. Tool not in groups
2. fileRegex blocking access
3. Mode not active

**Solutions:**
1. Add tool to groups
2. Check fileRegex pattern
3. Verify mode is selected

---

### Problem: Mode override not working
**Causes:**
1. Slug conflict
2. File location wrong
3. Syntax error

**Solutions:**
1. Use unique slug
2. Project: `.roomodes`, Global: `~/.roo/custom_modes.yaml`
3. Check YAML syntax

---

## Quick Reference Card

### Properties
```yaml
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

### Groups
```
read, edit, command, mcp
```

### Loading Priority
```
Project > Global > Built-in
```

---

*Last Updated: 2026-08-11*
