---
title: Custom Rules - Complete Guide
description: راهنمای کامل و جامع ایجاد و مدیریت قوانین سفارشی در Zoo Code
version: 1.0.0
last_updated: 2026-08-11
---

# Custom Rules - Complete Guide (راهنمای کامل قوانین سفارشی)

## 📋 Table of Contents
- [Overview](#overview)
- [Folder Structure](#folder-structure)
- [Naming Conventions](#naming-conventions)
- [Rule Properties](#rule-properties)
- [Tool Access & Permissions](#tool-access--permissions)
- [Global vs Project vs Mode Rules](#global-vs-project-vs-mode-rules)
- [Complete Examples](#complete-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

Custom Rules امکان تعریف قوانین و دستورالعمل‌هایی را فراهم می‌کند که رفتار Zoo Code رو در سطوح مختلف کنترل می‌کنند. Rules خودشان ابزار مستقل نیستند، بلکه **فقط متن راهنما** هستند که توسط Zoo Code خوانده می‌شوند.

---

## Folder Structure

### Global Rules
```
~/.roo/rules/
~/.roo/rules-{modeSlug}/
```

### Project Rules
```
.roo/rules/
.roo/rules-{modeSlug}/
.roorules
.roorules-{modeSlug}
```

### Legacy Files
```
AGENTS.md
```

---

## Naming Conventions

### فایل‌ها
- **فرمت:** kebab-case
- **پسوند:** `.md`
- **مثال‌ها:**
  - ✅ `style.md`
  - ✅ `testing.md`
  - ✅ `security.md`
  - ✅ `code-review.md`
  - ❌ `style_guide.md` (underscore)
  - ❌ `StyleGuide.md` (PascalCase)

### پوشه‌ها
- **فرمت:** kebab-case
- **الگو:** `rules-{modeSlug}`
- **مثال‌ها:**
  - ✅ `rules-code/`
  - ✅ `rules-architect/`
  - ✅ `rules-debug/`
  - ❌ `rules_Code/` (underscore)
  - ❌ `rulesCode/` (camelCase)

### file_path
- **Global:** `~/.roo/rules/{name}.md`
- **Global Mode:** `~/.roo/rules-{mode}/{name}.md`
- **Project:** `.roo/rules/{name}.md`
- **Project Mode:** `.roo/rules-{mode}/{name}.md`
- **Legacy:** `AGENTS.md`

---

## Rule Properties

### File Format
Rules فایل‌های Markdown معمولی هستند با فرمت زیر:

```markdown
# {Rule Title}

## Section 1
- Rule 1
- Rule 2

## Section 2
- Rule 3
- Rule 4
```

### Properties

Rules **هیچ frontmatter خاصی** ندارند. آنها فقط فایل‌های Markdown ساده هستند.

**ویژگی‌ها:**
- ❌ بدون frontmatter
- ❌ بدون properties خاص
- ✅ فقط متن آزاد Markdown
- ✅ خواندن خودکار توسط Zoo Code

---

## Tool Access & Permissions

### Rules چه دسترسی‌هایی دارند؟

**نکته مهم:** Custom Rules خودشان ابزار مستقل نیستند، بلکه **دستورالعمل‌های متنی** هستند که رفتار Zoo Code رو تحت تأثیر قرار می‌دهند.

---

### نحوه عملکرد

```
1. Zoo Code: هنگام شروع کار، فایل‌های rules رو می‌خونه
2. Zoo Code: قوانین رو در system prompt ادغام می‌کنه
3. Zoo Code: بر اساس قوانین رفتار می‌کنه
4. Zoo Code: ابزارها رو بر اساس قوانین استفاده می‌کنه
```

---

### دسترسی‌های مورد نیاز

Custom Rules به **هیچ ابزار خاصی** نیاز ندارند. آنها فقط فایل‌های Markdown هستند که توسط Zoo Code خوانده می‌شوند.

**اما:** قوانین می‌توانند رفتار ابزارها رو کنترل کنند. مثلاً:
- "از execute_command استفاده نکن" → Zoo Code از ابزار اجرا استفاده نمی‌کنه
- "فایل‌ها رو فقط بخوان" → Zoo Code از ابزارهای edit استفاده نمی‌کنه

---

### تأثیر بر ابزارها

Rules می‌توانند به‌صورت غیرمستقیم بر ابزارها تأثیر بگذارند:

```markdown
## Code Quality Rules
- Run ESLint before commits
- Use Prettier for formatting
- Write unit tests for all new functions
```

**تأثیر:**
- Zoo Code این قوانین رو در نظر می‌گیره
- هنگام نوشتن کد، از این استانداردها پیروی می‌کنه
- هنگام اجرای دستورات، این محدودیت‌ها رو رعایت می‌کنه

---

### محدودیت‌ها

1. **غیراجباری:** قوانین فقط راهنما هستند، اجباری نیستند
2. **وابستگی:** وابسته به درک Zoo Code از قوانین هستند
3. **تأیید:** قوانین تأیید ابزارها رو تغییر نمی‌دهند

---

### تفاوت با Modes

| ویژگی | Rules | Modes |
|-------|-------|-------|
| **نوع** | دستورالعمل متنی | حالت عملیاتی |
| **تأثیر** | رفتار رو هدایت می‌کنه | ابزارها رو کنترل می‌کنه |
| **اجبار** | غیراجباری | اجباری |
| **مثال** | "از Prettier استفاده کن" | Code Mode (دسترسی کامل) |

---

## Global vs Project vs Mode Rules

### Comparison Table

| ویژگی | Global Rules | Project Rules | Mode Rules |
|-------|--------------|---------------|------------|
| **مسیر فایل** | `~/.roo/rules/` | `.roo/rules/` | `.roo/rules-{mode}/` |
| **دامنه اعمال** | تمام پروژه‌ها | فقط پروژه جاری | فقط مود مشخص |
| **اولویت** | پایین‌تر | متوسط | بالاتر |
| **Version Control** | ❌ (شخصی) | ✅ (قابل اشتراک) | ✅ (قابل اشتراک) |
| **مناسب برای** | قوانین عمومی | قوانین پروژه | قوانین تخصصی مود |

---

### Loading Priority

```
1. Project Mode Rules (.roo/rules-{mode}/)
   ↓
2. Project Rules (.roo/rules/ or .roorules)
   ↓
3. Global Mode Rules (~/.roo/rules-{mode}/)
   ↓
4. Global Rules (~/.roo/rules/)
   ↓
5. Legacy Files (AGENTS.md)
```

**نکته:** اولویت بالاتر، override اولویت پایین‌تر.

---

### مثال عملی

اگر قوانین زیر وجود داشته باشند:

```
~/.roo/rules/style.md              # Global
.roo/rules/style.md                # Project
.roo/rules-code/style.md           # Project Mode
```

**نتیجه:**
- برای حالت Code: `.roo/rules-code/style.md` اعمال می‌شه
- برای حالت‌های دیگر: `.roo/rules/style.md` اعمال می‌شه
- اگر `.roo/rules/style.md` نباشه: `~/.roo/rules/style.md` اعمال می‌شه

---

## Complete Examples

### Example 1: Global Style Rules

```markdown
# فایل: ~/.roo/rules/style.md

# Global Style Rules

## TypeScript
- Use strict mode
- Prefer interfaces over types
- Use explicit return types
- Avoid `any` type

## React
- Use functional components with hooks
- Prefer named exports
- Use TypeScript for props
- Implement proper error boundaries

## Testing
- Write unit tests for all new functions
- Use Jest with React Testing Library
- Aim for 80% code coverage
- Test edge cases and error conditions

## Code Quality
- Run ESLint before commits
- Use Prettier for formatting
- Follow conventional commits
- Add JSDoc comments for complex functions
```

---

### Example 2: Project Security Rules

```markdown
# فایل: .roorules

# Project Security Rules

## Mandatory Rules
1. Never hardcode secrets or API keys
2. Use environment variables for configuration
3. Validate all user inputs
4. Implement rate limiting
5. Use HTTPS for all external requests

## Code Review Checklist
- [ ] No hardcoded credentials
- [ ] Input validation present
- [ ] SQL injection prevention
- [ ] XSS protection
- [ ] CSRF protection

## Tools Restriction
- Avoid `execute_command` for sensitive operations
- Use `read_file` instead of `cat` in terminal
- Prefer `apply_diff` over `write_to_file` for edits
- Never commit `.env` files
```

---

### Example 3: Mode-Specific Rules (Code Mode)

```markdown
# فایل: .roo/rules-code/react.md

# React Development Rules

## Component Structure
- Use functional components only
- Implement proper prop types with TypeScript
- Use React.memo for performance optimization
- Keep components small and focused

## State Management
- Use useState for local state
- Use context for global state
- Avoid unnecessary re-renders
- Use custom hooks for logic reuse

## Styling
- Use Tailwind CSS
- Follow BEM naming convention
- Keep styles minimal
- Use CSS modules for complex components

## Performance
- Lazy load heavy components
- Use useMemo for expensive calculations
- Use useCallback for event handlers
- Avoid inline functions in JSX
```

---

### Example 4: Mode-Specific Rules (Architect Mode)

```markdown
# فایل: .roo/rules-architect/design.md

# System Design Rules

## Architecture Principles
- Follow SOLID principles
- Implement separation of concerns
- Use design patterns appropriately
- Design for scalability and maintainability

## Documentation
- Create comprehensive diagrams (Mermaid)
- Document all API contracts (OpenAPI)
- Write architectural decision records (ADR)
- Maintain up-to-date README files

## Code Review Focus
- Focus on architecture, not implementation
- Check for SOLID principles
- Verify security considerations
- Ensure proper error handling

## Technology Selection
- Evaluate trade-offs
- Consider team expertise
- Assess long-term maintenance
- Document technology decisions
```

---

### Example 5: Legacy AGENTS.md

```markdown
# فایل: AGENTS.md

# AGENTS.md

This file provides guidance to agents when working with code in this repository.

## General Guidelines
- Follow TypeScript best practices
- Use functional components with React
- Write comprehensive tests
- Document all public APIs

## Code Style
- Use ESLint and Prettier
- Follow conventional commits
- Add JSDoc comments
- Keep functions small and focused

## Testing
- Write unit tests for all new features
- Use Jest with React Testing Library
- Aim for 80% code coverage
- Test edge cases and error conditions

## Security
- Never commit secrets
- Use environment variables
- Validate all inputs
- Implement proper authentication
```

---

## Best Practices

### 1. Clear and Concise
```markdown
# ✅ Good: Clear and specific
## TypeScript Rules
- Use strict mode
- Prefer interfaces over types
- Avoid `any` type

# ❌ Bad: Vague and unclear
## TypeScript Rules
- Write good TypeScript
- Follow best practices
```

---

### 2. Use Checklists
```markdown
# ✅ Good: Actionable checklist
## Code Review Checklist
- [ ] No hardcoded credentials
- [ ] Input validation present
- [ ] SQL injection prevention
- [ ] XSS protection

# ❌ Bad: Non-actionable
## Security
- Be secure
- Follow best practices
```

---

### 3. Provide Examples
```markdown
# ✅ Good: With examples
## Error Handling
```typescript
try {
  // operation
} catch (error) {
  logger.error('Operation failed', { error, context });
  throw new AppError('USER_FRIENDLY_MESSAGE', { cause: error });
}
```

# ❌ Bad: Without examples
## Error Handling
- Handle errors properly
```

---

### 4. Organize by Topic
```markdown
# ✅ Good: Organized structure
## TypeScript
- Rule 1
- Rule 2

## React
- Rule 1
- Rule 2

## Testing
- Rule 1
- Rule 2

# ❌ Bad: Random organization
## General
- TypeScript rule
- React rule
- Testing rule
- Another TypeScript rule
```

---

### 5. Version Control
```bash
# ✅ Good: Project rules in git
git add .roorules .roo/rules/
git commit -m "Add project rules"

# ❌ Bad: Personal rules in git
# Don't add ~/.roo/rules/ to git
```

---

### 6. Regular Review
```bash
# Review rules quarterly
# Remove outdated rules
# Add new rules as needed
# Update examples
```

---

## Troubleshooting

### Problem: Rules not loading
**Causes:**
1. Wrong file location
2. Incorrect file name
3. Syntax error in Markdown

**Solutions:**
1. Check file path matches expected location
2. Verify file name is kebab-case with `.md` extension
3. Validate Markdown syntax

---

### Problem: Rules not applied
**Causes:**
1. Rules too vague
2. Conflicting rules
3. Priority override

**Solutions:**
1. Make rules more specific
2. Remove conflicting rules
3. Check loading priority

---

### Problem: Rules conflict
**Causes:**
1. Same rule in multiple files
2. Contradictory instructions
3. Priority confusion

**Solutions:**
1. Keep rules in one place per level
2. Remove contradictions
3. Understand loading priority

---

### Problem: Mode-specific rules not working
**Causes:**
1. Wrong mode slug
2. Wrong file location
3. Mode not active

**Solutions:**
1. Verify mode slug matches
2. Check file is in `.roo/rules-{mode}/`
3. Ensure mode is selected

---

## Quick Reference Card

### File Locations
```
Global: ~/.roo/rules/{name}.md
Global Mode: ~/.roo/rules-{mode}/{name}.md
Project: .roo/rules/{name}.md
Project Mode: .roo/rules-{mode}/{name}.md
Legacy: AGENTS.md
```

### Naming
```
Files: kebab-case.md
Folders: kebab-case/
```

### Loading Priority
```
1. Project Mode Rules
2. Project Rules
3. Global Mode Rules
4. Global Rules
5. Legacy Files
```

### Properties
```
None - just Markdown files
```

### Tool Access
```
None - just text instructions
```

---

*Last Updated: 2026-08-11*
