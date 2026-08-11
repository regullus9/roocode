---
title: Skills - Complete Guide
description: راهنمای کامل و جامع ایجاد و مدیریت مهارت‌های سفارشی در Zoo Code
version: 1.0.0
last_updated: 2026-08-11
---

# Skills - Complete Guide (راهنمای کامل مهارت‌ها)

## 📋 Table of Contents
- [Overview](#overview)
- [Folder Structure](#folder-structure)
- [Naming Conventions](#naming-conventions)
- [Skill Properties](#skill-properties)
- [Tool Access & Permissions](#tool-access--permissions)
- [Global vs Project vs Mode Skills](#global-vs-project-vs-mode-skills)
- [Complete Examples](#complete-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

Skills بسته‌های دستورالعمل تخصصی وظیفه‌محور هستند که Zoo Code فقط در صورت نیاز بارگذاری می‌کند. برخلاف Rules که همیشه بارگذاری می‌شوند، Skills فقط در صورت مطابقت با درخواست فعال می‌شوند.

---

## Folder Structure

### Global Skills
```
~/.roo/skills/
~/.roo/skills-{modeSlug}/
```

### Project Skills
```
.roo/skills/
.roo/skills-{modeSlug}/
```

---

## Naming Conventions

### فایل SKILL.md
- **نام فایل:** همیشه `SKILL.md` (با حروف بزرگ)
- **الزامی:** نام فایل باید دقیقاً `SKILL.md` باشد

### پوشه مهارت
- **فرمت:** kebab-case
- **الگو:** `{skill-name}`
- **مثال‌ها:**
  - ✅ `create-component/`
  - ✅ `code-review/`
  - ✅ `database-migration/`
  - ❌ `create_component/` (underscore)
  - ❌ `createComponent/` (camelCase)

### نام مهارت (در SKILL.md)
- **فرمت:** kebab-case
- **محدودیت:** 1-64 کاراکتر
- **مجاز:** حروف کوچک، اعداد، خط تیره
- **مثال‌ها:**
  - ✅ `create-component`
  - ✅ `code-review`
  - ✅ `database-migration`
  - ❌ `create component` (فاصله)
  - ❌ `create_component` (underscore)

### file_path
- **Global:** `~/.roo/skills/{skill-name}/SKILL.md`
- **Global Mode:** `~/.roo/skills-{mode}/{skill-name}/SKILL.md`
- **Project:** `.roo/skills/{skill-name}/SKILL.md`
- **Project Mode:** `.roo/skills-{mode}/{skill-name}/SKILL.md`

---

## Skill Properties

### File Format
Skills فایل‌های Markdown با frontmatter YAML هستند:

```markdown
---
name: {skill-name}
description: {description}
---

# {Skill Title}

## Overview
{Description}

## Steps
1. {Step 1}
2. {Step 2}

## Notes
- {Note 1}
- {Note 2}
```

---

### Properties

#### 1. name (الزامی)
```yaml
---
name: create-component
---
```
شناسه یکتای مهارت. باید با نام پوشه مطابقت داشته باشد.

**الزامی:** ✅
**فرمت:** kebab-case
**محدودیت:** 1-64 کاراکتر

---

#### 2. description (الزامی)
```yaml
---
description: Create a new React component with proper structure
---
```
توضیحات مختصر مهارت.

**الزامی:** ✅
**فرمت:** متن آزاد
**حداکثر:** 1024 کاراکتر

---

#### 3. author (اختیاری)
```yaml
---
author: John Doe
---
```
نام نویسنده مهارت.

**الزامی:** ❌

---

#### 4. version (اختیاری)
```yaml
---
version: 1.0.0
---
```
نسخه مهارت.

**الزامی:** ❌

---

#### 5. tags (اختیاری)
```yaml
---
tags: [react, typescript, component]
---
```
برچسب‌ها برای دسته‌بندی.

**الزامی:** ❌

---

### Complete Frontmatter Example

```yaml
---
name: create-component
description: Create a new React component with proper structure and tests
author: John Doe
version: 1.0.0
tags: [react, typescript, component]
---
```

---

## Tool Access & Permissions

### Skills چه دسترسی‌هایی دارند؟

**نکته مهم:** Skills خودشان ابزار مستقل نیستند، بلکه **دستورالعمل‌های متنی** هستند که توسط Zoo Code اجرا می‌شوند.

---

### نحوه عملکرد

```
1. کاربر: /create-component Button
2. Zoo Code: ابزار run_slash_command رو فراخوانی می‌کنه
3. Zoo Code: فایل SKILL.md رو می‌خونه
4. Zoo Code: دستورالعمل‌ها رو اجرا می‌کنه
5. Zoo Code: از ابزارهای موجود در حالت جاری استفاده می‌کنه
```

---

### دسترسی‌های مورد نیاز

Skills به **هیچ ابزار خاصی** نیاز ندارند. آنها فقط فایل‌های Markdown هستند.

**اما:** Zoo Code باید ابزارهای لازم برای اجرای دستورات رو داشته باشه. مثلاً:
- اگر دستور شامل اجرای دستور باشه → نیاز به `execute_command`
- اگر دستور شامل ویرایش فایل باشه → نیاز به ابزارهای edit
- اگر دستور شامل خواندن فایل باشه → نیاز به `read_file`

---

### مثال عملی

**فایل:** `.roo/skills/create-component/SKILL.md`
```markdown
---
name: create-component
description: Create a new React component
---

# Create Component

## Steps

1. Create directory structure
   ```bash
   mkdir -p src/components/{name}
   ```

2. Create index.tsx
   ```typescript
   import React from 'react';
   
   interface {Name}Props {}
   
   export const {Name}: React.FC<{Name}Props> = () => {
     return <div>{Name}</div>;
   };
   ```

3. Create tests
   ```typescript
   import { render } from '@testing-library/react';
   import { {Name} } from '../index';
   
   describe('{Name}', () => {
     it('renders correctly', () => {
       render(<{Name} />);
     });
   });
   ```
```

**نیازمندی‌ها:**
- ابزار `execute_command` (برای اجرای mkdir)
- ابزار `write_to_file` (برای ایجاد فایل‌ها)

---

### محدودیت‌ها

1. **ابزار اجرا:** Skills خودشان ابزار اجرا ندارند
2. **وابستگی:** وابسته به ابزارهای موجود در حالت جاری هستند
3. **تأیید:** هر ابزار نیاز به تأیید کاربر دارد (مگر auto-approve فعال باشه)

---

### تفاوت با Modes و Rules

| ویژگی | Modes | Rules | Skills |
|-------|-------|-------|--------|
| **نوع** | حالت عملیاتی | دستورالعمل متنی | دستورالعمل تخصصی |
| **تأثیر** | ابزارها رو کنترل می‌کنه | رفتار رو هدایت می‌کنه | وظایف رو اجرا می‌کنه |
| **اجبار** | اجباری | غیراجباری | غیراجباری |
| **بارگذاری** | همیشه | همیشه | فقط در صورت نیاز |
| **مثال** | Code Mode | Style Rules | create-component |

---

## Global vs Project vs Mode Skills

### Comparison Table

| ویژگی | Global Skills | Project Skills | Mode Skills |
|-------|---------------|----------------|-------------|
| **مسیر فایل** | `~/.roo/skills/` | `.roo/skills/` | `.roo/skills-{mode}/` |
| **دامنه اعمال** | تمام پروژه‌ها | فقط پروژه جاری | فقط مود مشخص |
| **اولویت** | پایین‌تر | بالاتر | بالاتر |
| **Version Control** | ❌ (شخصی) | ✅ (قابل اشتراک) | ✅ (قابل اشتراک) |
| **مناسب برای** | مهارت‌های عمومی | مهارت‌های پروژه | مهارت‌های تخصصی مود |

---

### Loading Priority

```
1. Project Mode Skills (.roo/skills-{mode}/)
   ↓
2. Project Skills (.roo/skills/)
   ↓
3. Global Mode Skills (~/.roo/skills-{mode}/)
   ↓
4. Global Skills (~/.roo/skills/)
```

**نکته:** اولویت بالاتر، override اولویت پایین‌تر.

---

### مثال عملی

اگر مهارت‌های زیر وجود داشته باشند:

```
~/.roo/skills/create-component/         # Global
.roo/skills/create-component/           # Project
.roo/skills-code/create-component/      # Project Mode
```

**نتیجه:**
- برای حالت Code: `.roo/skills-code/create-component/` استفاده می‌شه
- برای حالت‌های دیگر: `.roo/skills/create-component/` استفاده می‌شه
- اگر `.roo/skills/create-component/` نباشه: `~/.roo/skills/create-component/` استفاده می‌شه

---

## Complete Examples

### Example 1: React Component Skill

**فایل:** `.roo/skills/create-component/SKILL.md`
```markdown
---
name: create-component
description: Create a new React component with proper structure
---

# Create React Component

## Overview
This skill creates a new React component with TypeScript, tests, and proper structure.

## Prerequisites
- React project setup
- TypeScript configured
- Jest and React Testing Library installed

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
    expect(screen.getByText('Hello')).toBeInTheDocument();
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

### Example 2: Code Review Skill

**فایل:** `.roo/skills/code-review/SKILL.md`
```markdown
---
name: code-review
description: Comprehensive code review checklist and guidelines
---

# Code Review Skill

## Overview
This skill provides a structured approach to code reviews.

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

1. **Start with high-level architecture**
   - Understand the purpose
   - Check design patterns

2. **Review security considerations**
   - Look for vulnerabilities
   - Check authentication/authorization

3. **Check code quality**
   - Readability
   - Maintainability
   - Documentation

4. **Verify tests**
   - Coverage
   - Edge cases
   - Assertions

5. **Provide feedback**
   - Be constructive
   - Suggest improvements
   - Prioritize issues

## Notes
- Focus on important issues
- Be constructive, not critical
- Suggest solutions, not just problems
```

---

### Example 3: Database Migration Skill

**فایل:** `.roo/skills/database-migration/SKILL.md`
```markdown
---
name: database-migration
description: Guide for safe database migrations
---

# Database Migration Skill

## Overview
This skill guides you through safe database migration practices.

## Before Migration

### 1. Backup Database
```bash
pg_dump database_name > backup_$(date +%Y%m%d_%H%M%S).sql
```

### 2. Review Migration Script
- Check for data loss
- Verify indexes
- Test on staging first

### 3. Create Rollback Plan
- Document rollback steps
- Test rollback procedure

## During Migration

### 1. Run Migration
```bash
npm run migrate
```

### 2. Monitor Progress
- Watch for errors
- Monitor performance

### 3. Verify Results
- Check data integrity
- Run smoke tests

## After Migration

### 1. Update Documentation
- Update schema docs
- Update API docs

### 2. Notify Team
- Send notification
- Document changes

### 3. Monitor Application
- Watch for errors
- Monitor performance

## Rollback Procedure
```bash
# If something goes wrong
npm run migrate:rollback
```

## Best Practices
- Always backup before migration
- Test on staging environment
- Use transactions for atomicity
- Keep migrations small and focused
```

---

### Example 4: MCP Server Creation Skill

**فایل:** `~/.roo/skills/create-mcp-server/SKILL.md`
```markdown
---
name: create-mcp-server
description: Step-by-step guide for creating MCP servers
---

# Create MCP Server

## Overview
This skill guides you through creating a new MCP server.

## Prerequisites
- Node.js 18+
- TypeScript knowledge
- MCP protocol understanding

## Steps

### 1. Project Setup
```bash
mkdir my-mcp-server
cd my-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk
npm install -D typescript @types/node
```

### 2. Create Server Structure
```
src/
├── index.ts        # Entry point
├── server.ts       # MCP server
└── tools/          # Tool implementations
```

### 3. Implement Server
```typescript
// src/server.ts
import { Server } from '@modelcontextprotocol/sdk/server';

export const server = new Server(
  { name: 'my-server', version: '1.0.0' },
  { capabilities: { tools: {} } }
);
```

### 4. Implement Tools
```typescript
// src/tools/my-tool.ts
export const myTool = {
  name: 'my_tool',
  description: 'My custom tool',
  inputSchema: {
    type: 'object',
    properties: {
      param: { type: 'string' }
    }
  }
};
```

### 5. Test Server
```bash
npx ts-node src/index.ts
```

## Best Practices
- Use TypeScript for type safety
- Implement proper error handling
- Add comprehensive logging
- Write tests for all tools

## Resources
- [MCP Documentation](https://modelcontextprotocol.io)
- [Example Servers](https://github.com/modelcontextprotocol/servers)
```

---

## Best Practices

### 1. Clear Structure
```markdown
# ✅ Good: Well-structured
---
name: my-skill
description: My skill description
---

# Skill Title

## Overview
Brief introduction

## Prerequisites
What's needed

## Steps
1. Step one
2. Step two

## Notes
- Important notes

# ❌ Bad: Poorly structured
---
name: my-skill
description: My skill
---

Do stuff here and there.
Maybe follow these steps.
```

---

### 2. Specific Steps
```markdown
# ✅ Good: Specific and actionable
## Steps

### 1. Create Directory
```bash
mkdir -p src/components/{name}
```

### 2. Create File
```typescript
// Code example
```

# ❌ Bad: Vague and unclear
## Steps

1. Do something
2. Create stuff
3. Finish
```

---

### 3. Include Examples
```markdown
# ✅ Good: With code examples
## Create Component
```typescript
import React from 'react';

export const MyComponent = () => {
  return <div>Hello</div>;
};
```

# ❌ Bad: Without examples
## Create Component
Just create a React component.
```

---

### 4. Add Notes
```markdown
# ✅ Good: With helpful notes
## Notes
- Use TypeScript for type safety
- Add proper documentation
- Include unit tests

# ❌ Bad: Without notes
## Steps
1. Create component
2. Add tests
```

---

### 5. Use Bundled Files
```
.roo/skills/my-skill/
├── SKILL.md
├── templates/
│   ├── component.tsx
│   └── test.tsx
├── scripts/
│   └── setup.sh
└── examples/
    └── example-project/
```

**نکته:** فایل‌های bundled فقط در صورت مراجعه در SKILL.md کشف می‌شوند.

---

### 6. Version Control
```bash
# ✅ Good: Project skills in git
git add .roo/skills/
git commit -m "Add database migration skill"

# ❌ Bad: Personal skills in git
# Don't add ~/.roo/skills/ to git
```

---

## Troubleshooting

### Problem: Skill not discovered
**Causes:**
1. Wrong file name (not SKILL.md)
2. Wrong folder structure
3. Invalid frontmatter

**Solutions:**
1. Verify file is named exactly `SKILL.md`
2. Check folder structure: `.roo/skills/{name}/SKILL.md`
3. Validate YAML frontmatter

---

### Problem: Skill not loading
**Causes:**
1. Invalid frontmatter syntax
2. Missing required fields
3. Name mismatch

**Solutions:**
1. Check YAML syntax
2. Ensure `name` and `description` are present
3. Verify `name` matches folder name

---

### Problem: Bundled files not found
**Causes:**
1. Files not referenced in SKILL.md
2. Wrong file paths
3. Files in wrong location

**Solutions:**
1. Reference files in SKILL.md
2. Check file paths are correct
3. Ensure files are in skill folder

---

### Problem: Skill not matching
**Causes:**
1. Description doesn't match request
2. Skill in wrong scope
3. Priority override

**Solutions:**
1. Update description to be more specific
2. Check skill is in correct location
3. Understand loading priority

---

## Quick Reference Card

### File Structure
```
.roo/skills/{skill-name}/
├── SKILL.md           # Required
├── templates/         # Optional
├── scripts/           # Optional
└── examples/          # Optional
```

### Frontmatter
```yaml
---
name: {skill-name}           # Required, kebab-case
description: {description}   # Required
author: {name}              # Optional
version: {version}          # Optional
tags: [tag1, tag2]          # Optional
---
```

### File Locations
```
Global: ~/.roo/skills/{name}/SKILL.md
Global Mode: ~/.roo/skills-{mode}/{name}/SKILL.md
Project: .roo/skills/{name}/SKILL.md
Project Mode: .roo/skills-{mode}/{name}/SKILL.md
```

### Naming
```
Folder: kebab-case
File: SKILL.md (exact)
Name: kebab-case (1-64 chars)
```

### Loading Priority
```
1. Project Mode Skills
2. Project Skills
3. Global Mode Skills
4. Global Skills
```

---

*Last Updated: 2026-08-11*
