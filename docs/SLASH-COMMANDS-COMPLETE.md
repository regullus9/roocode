---
title: Slash Commands - Complete Guide
description: راهنمای کامل و جامع ایجاد و مدیریت دستورات اسلشی در Zoo Code
version: 1.0.0
last_updated: 2026-08-11
---

# Slash Commands - Complete Guide (راهنمای کامل دستورات اسلشی)

## 📋 Table of Contents
- [Overview](#overview)
- [Folder Structure](#folder-structure)
- [Naming Conventions](#naming-conventions)
- [Command Properties](#command-properties)
- [Tool Access & Permissions](#tool-access--permissions)
- [Global vs Project Commands](#global-vs-project-commands)
- [Complete Examples](#complete-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

Slash Commands دستورات سفارشی هستند که با `/` شروع می‌شوند و برای اتوماسیون وظایف تکراری و بازیابی سریع دستورالعمل‌ها استفاده می‌شوند.

---

## Folder Structure

### Global Commands
```
~/.roo/commands/
```

### Project Commands
```
.roo/commands/
```

---

## Naming Conventions

### فایل دستور
- **فرمت:** kebab-case
- **پسوند:** `.md`
- **نام فایل = نام دستور**
- **مثال‌ها:**
  - ✅ `deploy.md` → `/deploy`
  - ✅ `code-review.md` → `/code-review`
  - ✅ `create-component.md` → `/create-component`
  - ❌ `deploy_staging.md` (underscore)
  - ❌ `Deploy.md` (PascalCase)

### file_path
- **Global:** `~/.roo/commands/{name}.md`
- **Project:** `.roo/commands/{name}.md`

---

## Command Properties

### File Format
Slash Commands فایل‌های Markdown با frontmatter اختیاری هستند:

```markdown
---
title: {Command Title}
description: {Description}
---

# {Command Title}

## Overview
{Description}

## Steps
1. {Step 1}
2. {Step 2}

## Example
```
{Example}
```
```

---

### Properties

#### 1. title (اختیاری)
```yaml
---
title: Deploy to Staging
---
```
عنوان نمایشی دستور.

**الزامی:** ❌
**فرمت:** متن آزاد

---

#### 2. description (اختیاری)
```yaml
---
description: Deploy the application to staging environment
---
```
توضیحات مختصر دستور.

**الزامی:** ❌
**فرمت:** متن آزاد

---

#### 3. scope (اختیاری)
```yaml
---
scope: global  # یا project
---
```
دامنه دستور.

**الزامی:** ❌
**مقادیر:** `global`, `project`

---

### Complete Frontmatter Example

```yaml
---
title: Deploy to Staging
description: Deploy the application to staging environment
scope: project
---
```

---

### Content Format

محتوای دستور باید شامل موارد زیر باشد:

```markdown
---
title: Deploy to Staging
description: Deploy the application
---

# Deploy to Staging

## Overview
This command deploys the application to staging environment.

## Prerequisites
- Tests must pass
- Build must succeed

## Steps

### 1. Run Tests
```bash
npm test
```

### 2. Build Project
```bash
npm run build
```

### 3. Deploy
```bash
npm run deploy:staging
```

## Rollback
If something goes wrong:
```bash
npm run rollback:staging
```

## Notes
- Make sure all tests pass before deploying
- Check staging environment after deployment
```

---

## Tool Access & Permissions

### Slash Commands چه دسترسی‌هایی دارند؟

**نکته مهم:** Slash Commands خودشان ابزار مستقل نیستند، بلکه **دستورالعمل‌های متنی** هستند که توسط `run_slash_command` tool اجرا می‌شوند.

---

### نحوه عملکرد

```
1. کاربر: /deploy
2. Zoo Code: ابزار run_slash_command رو فراخوانی می‌کنه
3. Zoo Code: فایل deploy.md رو می‌خونه
4. Zoo Code: دستورالعمل‌ها رو اجرا می‌کنه
5. Zoo Code: از ابزارهای دیگر استفاده می‌کنه (بر اساس دستورالعمل)
```

---

### دسترسی‌های مورد نیاز

Slash Commands به **هیچ ابزار خاصی** نیاز ندارند. آنها فقط دستورالعمل‌های متنی هستند.

**اما:** Zoo Code باید ابزارهای لازم برای اجرای دستورات رو داشته باشه. مثلاً:
- اگر دستور شامل اجرای دستور باشه → نیاز به `execute_command`
- اگر دستور شامل ویرایش فایل باشه → نیاز به ابزارهای edit
- اگر دستور شامل خواندن فایل باشه → نیاز به `read_file`

---

### مثال عملی

**فایل:** `.roo/commands/deploy.md`
```markdown
---
title: Deploy to Staging
description: Deploy the application to staging
---

# Deploy to Staging

## Steps

1. Run tests
   ```bash
   npm test
   ```

2. Build project
   ```bash
   npm run build
   ```

3. Deploy
   ```bash
   npm run deploy:staging
   ```
```

**نیازمندی‌ها:**
- ابزار `execute_command` (برای اجرای دستورات bash)
- ابزار `read_file` (برای خواندن فایل‌ها در صورت نیاز)

---

### محدودیت‌ها

1. **ابزار اجرا:** Slash Commands خودشان ابزار اجرا ندارند
2. **وابستگی:** وابسته به ابزارهای موجود در حالت جاری هستند
3. **تأیید:** هر ابزار نیاز به تأیید کاربر دارد (مگر auto-approve فعال باشه)
4. **آرگومان:** حداکثر 10 آرگومان

---

### تفاوت با Modes, Rules, Skills

| ویژگی | Modes | Rules | Skills | Slash Commands |
|-------|-------|-------|--------|----------------|
| **نوع** | حالت عملیاتی | دستورالعمل متنی | دستورالعمل تخصصی | دستور اجرایی |
| **تأثیر** | ابزارها رو کنترل می‌کنه | رفتار رو هدایت می‌کنه | وظایف رو اجرا می‌کنه | دستورات رو اجرا می‌کنه |
| **اجبار** | اجباری | غیراجباری | غیراجباری | غیراجباری |
| **اجرا** | همیشه | همیشه | فقط در صورت نیاز | فقط با `/command` |
| **مثال** | Code Mode | Style Rules | create-component | /deploy |

---

## Global vs Project Commands

### Comparison Table

| ویژگی | Global Commands | Project Commands |
|-------|-----------------|------------------|
| **مسیر فایل** | `~/.roo/commands/` | `.roo/commands/` |
| **دامنه اعمال** | تمام پروژه‌ها | فقط پروژه جاری |
| **اولویت** | پایین‌تر | بالاتر |
| **Version Control** | ❌ (شخصی) | ✅ (قابل اشتراک) |
| **مناسب برای** | دستورات عمومی | دستورات اختصاصی پروژه |

---

### Loading Priority

```
1. Project Commands (.roo/commands/)
   ↓
2. Global Commands (~/.roo/commands/)
   ↓
3. Built-in Commands (/init)
```

**نکته:** اولویت بالاتر، override اولویت پایین‌تر.

---

### مثال عملی

اگر دستورات زیر وجود داشته باشند:

```
~/.roo/commands/deploy.md              # Global
.roo/commands/deploy.md                # Project
```

**نتیجه:**
- `.roo/commands/deploy.md` استفاده می‌شه (اولویت بالاتر)
- اگر `.roo/commands/deploy.md` نباشه: `~/.roo/commands/deploy.md` استفاده می‌شه

---

## Complete Examples

### Example 1: Deploy Command

**فایل:** `.roo/commands/deploy.md`
```markdown
---
title: Deploy to Staging
description: Deploy the application to staging environment
---

# Deploy to Staging

## Overview
This command deploys the application to the staging environment.

## Prerequisites
- All tests must pass
- Build must succeed
- Database migrations must be up to date

## Steps

### 1. Run Tests
```bash
npm test
```

### 2. Build Project
```bash
npm run build
```

### 3. Run Database Migrations
```bash
npm run migrate
```

### 4. Deploy to Staging
```bash
npm run deploy:staging
```

### 5. Verify Deployment
```bash
npm run verify:staging
```

## Rollback Procedure
If something goes wrong:
```bash
npm run rollback:staging
```

## Notes
- Make sure all tests pass before deploying
- Check staging environment after deployment
- Notify team after successful deployment
```

---

### Example 2: Create Component Command

**فایل:** `.roo/commands/create-component.md`
```markdown
---
title: Create Component
description: Create a new React component with proper structure
---

# Create Component

## Overview
This command creates a new React component with TypeScript, tests, and proper structure.

## Usage
```
/create-component {component-name}
```

## Steps

### 1. Create Directory Structure
```bash
mkdir -p src/components/{component-name}
```

### 2. Create Component File
```typescript
// src/components/{component-name}/index.tsx
import React from 'react';

interface {ComponentName}Props {
  // Define props here
}

export const {ComponentName}: React.FC<{ComponentName}Props> = (props) => {
  return (
    <div>
      {/* Component content */}
    </div>
  );
};
```

### 3. Create Styles
```css
/* src/components/{component-name}/styles.css */
.component {
  /* Styles here */
}
```

### 4. Create Tests
```typescript
// src/components/{component-name}/__tests__/index.test.tsx
import { render, screen } from '@testing-library/react';
import { {ComponentName} } from '../index';

describe('{ComponentName}', () => {
  it('renders correctly', () => {
    render(<{ComponentName} />);
  });
});
```

### 5. Export Component
```typescript
// src/components/index.ts
export { {ComponentName} } from './{component-name}';
```

## Notes
- Use TypeScript for props
- Add proper documentation
- Include unit tests
- Follow naming conventions
```

---

### Example 3: Run Tests Command

**فایل:** `.roo/commands/test.md`
```markdown
---
title: Run Tests
description: Run all tests with coverage
---

# Run Tests

## Overview
This command runs all tests with coverage report.

## Steps

### 1. Run Unit Tests
```bash
npm run test:unit
```

### 2. Run Integration Tests
```bash
npm run test:integration
```

### 3. Generate Coverage Report
```bash
npm run test:coverage
```

### 4. Open Coverage Report
```bash
open coverage/lcov-report/index.html
```

## Notes
- All tests must pass
- Coverage must be above 80%
- Check coverage report for gaps
```

---

### Example 4: Database Migration Command

**فایل:** `.roo/commands/migrate.md`
```markdown
---
title: Database Migration
description: Run database migrations
---

# Database Migration

## Overview
This command runs database migrations safely.

## Before Migration

### 1. Backup Database
```bash
pg_dump database_name > backup_$(date +%Y%m%d_%H%M%S).sql
```

### 2. Check Current State
```bash
npm run migrate:status
```

## During Migration

### 1. Run Migrations
```bash
npm run migrate
```

### 2. Verify Migration
```bash
npm run migrate:verify
```

## After Migration

### 1. Run Tests
```bash
npm test
```

### 2. Update Documentation
- Update schema docs
- Update API docs

## Rollback
If something goes wrong:
```bash
npm run migrate:rollback
```

## Notes
- Always backup before migration
- Test on staging first
- Keep migrations small and focused
```

---

### Example 5: Code Review Command

**فایل:** `~/.roo/commands/review.md`
```markdown
---
title: Code Review
description: Comprehensive code review checklist
---

# Code Review

## Overview
This command provides a structured approach to code reviews.

## Checklist

### Functionality
- [ ] Code does what it's supposed to do
- [ ] Edge cases are handled
- [ ] Error handling is appropriate

### Code Quality
- [ ] Code is readable and well-organized
- [ ] No code duplication
- [ ] Meaningful variable/function names
- [ ] Proper comments where needed

### Security
- [ ] No hardcoded secrets
- [ ] Input validation
- [ ] SQL injection prevention
- [ ] XSS protection

### Performance
- [ ] No unnecessary computations
- [ ] Efficient algorithms
- [ ] Proper memory management

### Testing
- [ ] Unit tests present
- [ ] Tests cover edge cases
- [ ] Tests are maintainable

## Steps

1. **Read the Code**
   - Understand the purpose
   - Check for obvious issues

2. **Run Tests**
   ```bash
   npm test
   ```

3. **Check Security**
   - Scan for vulnerabilities
   - Review authentication

4. **Provide Feedback**
   - Be constructive
   - Suggest improvements
```

---

### Example 6: Init Command (Built-in)

**نکته:** دستور `/init` یک دستور built-in است و نیازی به ایجاد فایل ندارد.

**عملکرد:**
- تحلیل پایگاه کد
- ایجاد مستندات
- تشخیص تکنولوژی‌ها
- ایجاد ساختار پروژه

---

## Best Practices

### 1. Clear Structure
```markdown
# ✅ Good: Well-structured
---
title: Deploy to Staging
description: Deploy the application
---

# Deploy to Staging

## Overview
Brief description

## Prerequisites
- Requirement 1
- Requirement 2

## Steps

### 1. Step One
```bash
command1
```

### 2. Step Two
```bash
command2
```

## Notes
- Important note 1
- Important note 2

# ❌ Bad: Poorly structured
---
title: Deploy
---

Just run these commands:
npm test
npm build
npm deploy
```

---

### 2. Include Examples
```markdown
# ✅ Good: With examples
## Usage
```
/create-component Button
```

## Steps
1. Create directory
2. Create files

# ❌ Bad: Without examples
## Steps
1. Create component
2. Add tests
```

---

### 3. Add Notes
```markdown
# ✅ Good: With helpful notes
## Notes
- Always backup before running
- Test on staging first
- Notify team after completion

# ❌ Bad: Without notes
## Steps
1. Run migration
2. Deploy
```

---

### 4. Use Prerequisites
```markdown
# ✅ Good: With prerequisites
## Prerequisites
- All tests must pass
- Build must succeed
- Database must be backed up

# ❌ Bad: Without prerequisites
## Steps
1. Deploy (might fail without checks)
```

---

### 5. Version Control
```bash
# ✅ Good: Project commands in git
git add .roo/commands/
git commit -m "Add deploy command"

# ❌ Bad: Personal commands in git
# Don't add ~/.roo/commands/ to git
```

---

### 6. Test Commands
```bash
# Test command before sharing
/create-component TestComponent
# Verify output is correct
```

---

## Troubleshooting

### Problem: Command not found
**Causes:**
1. Wrong file name
2. Wrong file location
3. File extension wrong

**Solutions:**
1. Check file name matches command name
2. Verify file is in `.roo/commands/` or `~/.roo/commands/`
3. Ensure file has `.md` extension

---

### Problem: Command not executing
**Causes:**
1. Invalid YAML frontmatter
2. Syntax error in Markdown
3. Command requires tools not available

**Solutions:**
1. Check YAML syntax
2. Validate Markdown
3. Ensure required tools are available

---

### Problem: Command using wrong tools
**Causes:**
1. Command requires tools not in current mode
2. Tool not available
3. Auto-approve not enabled

**Solutions:**
1. Switch to mode with required tools
2. Check tool availability
3. Enable auto-approve or manually approve

---

### Problem: Command priority wrong
**Causes:**
1. Same command in multiple locations
2. Priority confusion
3. Built-in command override

**Solutions:**
1. Keep command in one place
2. Understand loading priority
3. Don't override built-in commands

---

### Problem: Arguments not working
**Causes:**
1. Too many arguments (max 10)
2. Argument parsing error
3. Wrong argument format

**Solutions:**
1. Reduce number of arguments
2. Check argument parsing
3. Use correct format

---

## Quick Reference Card

### File Structure
```
.roo/commands/
├── deploy.md
├── test.md
├── create-component.md
└── migrate.md
```

### File Format
```yaml
---
title: {Title}           # Optional
description: {Desc}      # Optional
scope: {global|project}  # Optional
---

# {Title}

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

### Naming
```
Files: kebab-case.md
Commands: /{kebab-case}
```

### Loading Priority
```
1. Project Commands
2. Global Commands
3. Built-in Commands
```

### Usage
```
/command-name
/command-name arg1 arg2
```

### Limits
```
Max arguments: 10
Max command name: 64 chars
```

---

*Last Updated: 2026-08-11*
