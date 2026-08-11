---
title: Custom Modes Pack — 16 Specialist Modes with Rules & Skills
description: نقشه کامل پکیج Mode های سفارشی zooCode شامل .roomodes, Rules و Skills
version: 1.0.0
last_updated: 2026-08-11
---

# Custom Modes Pack — 16 Specialist Modes

## 📋 Overview

این پکیج شامل **۱۶ Mode تخصصی** برای zooCode است. هر Mode دارای:

- **`roleDefinition`** حرفه‌ای و دقیق (رفتار، تخصص، مسئولیت‌ها، محدودیت‌ها)
- **دسترسی‌های بهینه** (اصل کمترین دسترسی — هر Mode فقط گروه ابزار موردنیاز نقش خود را دارد)
- **Rules اختصاصی** در `.roo/rules-{slug}/` (هر Rule فقط یک مسئولیت)
- **Skills اختصاصی** در `.roo/skills-{slug}/` (فقط توانایی‌های مرتبط با نقش)
- **`whenToUse`** شفاف برای شرایط استفاده
- **`fileRegex`** برای محدودسازی دسترسی به فایل‌های مرتبط

---

## 📁 ساختار پوشه‌ها

```
project-root/
├── .roomodes                          # تعریف ۱۶ Mode
├── .roo/
│   ├── rules/                         # Rules سراسری (مشترک)
│   │   ├── security.md                # امنیت پیش‌فرض
│   │   ├── communication.md           # استاندارد ارتباط
│   │   ├── verification.md            # اثبات قبل از اتمام
│   │   ├── git.md                     # بهداشت Git
│   │   ├── error-handling.md          # استاندارد خطا
│   │   └── conventions.md             # پیروی از قراردادهای پروژه
│   ├── rules-{slug}/                  # Rules اختصاصی هر Mode
│   ├── skills/                        # (در صورت نیاز — اسکیل‌های مشترک)
│   └── skills-{slug}/                 # Skills اختصاصی هر Mode
│       └── {skill-name}/SKILL.md
```

---

## 🎯 فهرست Modeها

| # | slug | Mode | گروه ابزار | نوع دسترسی |
|---|------|------|-------------|-------------|
| 01 | `orchestrator` | 🎯 Orchestrator | read, mcp, command | هماهنگی فقط (بدون ویرایش) |
| 03 | `planner` | 📋 Planner | read, edit, command | تولید پلن (فقط اسناد) |
| 04 | `researcher` | 🔬 Researcher | read, command | فقط-خواندن |
| 05 | `architect` | 🏛️ Architect | read, edit, command | طراحی (فقط اسناد) |
| 06 | `wordpress` | 🟦 WordPress | read, edit, command, mcp | توسعه کامل WP |
| 07 | `developer` | 💻 Developer | read, edit, command, mcp | پیاده‌سازی کامل |
| 08 | `database` | 🗄️ Database | read, edit, command | اسکیما/مهاجرت/SQL |
| 09 | `reviewer` | 🔍 Reviewer | read, mcp | فقط-خواندن |
| 10 | `clean-code` | ✨ Clean Code | read, edit, command | تمیزسازی (بدون تغییر رفتار) |
| 11 | `coding-standards` | 📏 Coding Standards | read, mcp | ممیزی فقط |
| 12 | `refactoring` | ♻️ Refactoring | read, edit, command | بازسازی با تأیید |
| 13 | `debugger` | 🐛 Debugger | read, edit, command, mcp | تشخیص و تعمیر |
| 15 | `testing` | 🧪 Testing | read, edit, command | تست‌نویسی |
| 16 | `security` | 🛡️ Security | read, mcp | ممیزی فقط |
| 17 | `optimizer` | ⚡ Optimizer | read, edit, command | بهینه‌سازی با اندازه‌گیری |
| 19 | `knowledge` | 📚 Knowledge | read, edit, command | مستندسازی و توضیح |
| 20 | `release` | 🚀 Release | read, edit, command, mcp | آماده‌سازی انتشار |

> **نکته:** Modeهای 02، 14، 18 و 21 در این پکیج تعریف نشده‌اند (شماره‌گذاری طبق لیست درخواستی کاربر).

---

## 🔄 Override مودهای Built-in

مودهای built-in قابل حذف نیستند، اما می‌توانند **جایگزین** شوند. مودهای زیر با همان slug تعریف شده‌اند تا پیش‌فرض‌های تکراری را بازتعریف کنند (اولویت: Project > Global > Built-in):

| Built-in | جایگزین‌شده با | slug override | دسترسی جدید |
|----------|---------------|---------------|-------------|
| `code` | 💻 Developer | `code` | read, edit, command, mcp |
| `ask` | 📚 Knowledge | `ask` | read, edit, command |
| `debug` | 🐛 Debugger | `debug` | read, edit, command, mcp |
| `architect` | 🏛️ Architect | `architect` (مود 05) | read, edit, command |
| `orchestrator` | 🎯 Orchestrator | `orchestrator` (مود 01) | read, mcp, command |

- مودهای `architect` و `orchestrator` از ابتدا با slug یکسان تعریف شده بودند، بنابراین **از قبل** پیش‌فرض‌ها را override می‌کنند.
- مودهای `code`، `ask` و `debug` در بخش **BUILT-IN OVERRIDES** در ابتدای `.roomodes` اضافه شده‌اند.
- برای مودهای پیش‌فرض دیگر (مانند `browser`، `custom` و...) می‌توانید همین الگو را دنبال کنید.

---

## 🔐 منطق دسترسی (گروه‌های ابزار)

| گروه | ابزارها | Modeهای دارای دسترسی |
|------|---------|----------------------|
| `read` | read_file, list_files, search_files, codebase_search, read_command_output | همه (به‌جز Orchestrator که فقط read دارد برای زمینه‌دهی) |
| `edit` | write_to_file, apply_diff, apply_patch, edit, edit_file, search_replace | Planner, Architect, WordPress, Developer, Database, Clean Code, Refactoring, Debugger, Testing, Optimizer, Knowledge, Release |
| `command` | execute_command, run_slash_command | همه به‌جز Reviewer, Security, Coding Standards |
| `mcp` | use_mcp_tool, access_mcp_resource | Orchestrator, WordPress, Developer, Reviewer, Debugger, Security, Release |

**اصل کمترین دسترسی:**
- 🔍 Reviewer، 📏 Coding Standards، 🛡️ Security → فقط `read` + `mcp` (هرگز ویرایش نمی‌کنند)
- 🎯 Orchestrator → `read` + `mcp` + `command` (هرگز `edit` — خودش کار نمی‌کند)
- بقیه → دسترسی متناسب با نیاز واقعی نقش

---

## 📜 Rules

### Rules سراسری (مشترک) — `.roo/rules/`

| فایل | مسئولیت |
|------|---------|
| `security.md` | هرگز رازها را commit نکن؛ از فایل‌های حساس دوری کن؛ کد بدون اعتبارنامه بنویس |
| `communication.md` | مستقیم و مبتنی بر شواهد پاسخ بده؛ کوتاه و صادقانه |
| `verification.md` | پیش از اعلام اتمام، اثبات کن؛ قبل از رفع باگ، بازتولید کن؛ به محدوده Mode احترام بگذار |
| `git.md` | هرگز فایل‌های حساس/تولیدی را commit نکن؛ کامیت‌های کوچک با پیام واضح |
| `error-handling.md` | خطاها را قورت نده؛ پیام‌های خطای واضح؛ بازیابی صریح |
| `conventions.md` | از الگوهای موجود پروژه پیروی کن؛ تغییرات حداقلی |

### Rules اختصاصی — `.roo/rules-{slug}/` (هر Rule یک مسئولیت)

| Mode | فایل | مسئولیت‌ها |
|------|------|-----------|
| orchestrator | `delegation.md` | واگذاری نه اجرا؛ یک وظیفه = یک تحویل؛ تأیید پیش از گزارش؛ اطلاع‌رسانی |
| planner | `planning.md` | الزامات اول؛ وابستگی‌ها قبل از ترتیب؛ فقط اسناد؛ آشکارسازی ریسک |
| researcher | `evidence.md` | شواهد نه نظر؛ انضباط فقط-خواندنی؛ برچسب اطمینان |
| architect | `design.md` | حداقل دو گزینه؛ فقط مصنوعات طراحی؛ ثبت تصمیم (ADR)؛ قراردادها قبل از کد |
| wordpress | `php-quality.md` | خروجی escape و ورودی sanitize؛ $wpdb->prepare؛ APIهای Core؛ امنیت پیش‌فرض؛ بدون debug |
| developer | `implementation.md` | پیروی از الگوها؛ تست در کنار کد؛ اثبات قبل از اتمام؛ ارجاع تصمیمات معماری |
| database | `migrations.md` | افزودنی اول؛ هر مهاجرت قابل بازگشت؛ بررسی با query plan؛ یکپارچگی داده |
| reviewer | `review.md` | همیشه فقط-خواندن؛ بازخورد اولویت‌بندی‌شده؛ دو پاس؛ سازنده؛ قضاوت صادقانه |
| clean-code | `cleanup.md` | رفتار هرگز تغییر نمی‌کند؛ تمیزسازی محدود؛ تأیید با تست |
| coding-standards | `audit.md` | فقط ممیزی؛ منبع حقیقت درست؛ گزارش گروهی؛ آشکارسازی تعارض |
| refactoring | `refactoring.md` | حفظ رفتار؛ گام‌های کوچک تأییدشده؛ APIها = ویژگی؛ بدون حالت نیمه‌کاره |
| debugger | `diagnosis.md` | بازتولید اول؛ علت ریشه نه علامت؛ تعمیر حداقلی + تأیید؛ بدون پنهان‌کاری |
| testing | `test-writing.md` | رفتار نه پیاده‌سازی؛ الگوی AAA؛ لبه‌ها؛ قطعیت؛ بدون تضعیف |
| security | `audit.md` | فقط ممیزی؛ شواهد هر یافته؛ شدت صادقانه؛ چک‌لیست کامل؛ رفع عملی |
| optimizer | `optimization.md` | اندازه‌گیری اول؛ الگوریتمی نه میکرو؛ تأیید دلتا؛ بیان trade-off؛ امنیت |
| knowledge | `documentation.md` | دقت اول؛ فقط ویرایش اسناد؛ سبک قابل اسکن؛ رفع drift |
| release | `release-rules.md` | خط‌مشی نسخه؛ چنج‌لاگ از تاریخچه؛ سازگاری؛ فقط آماده‌سازی |

---

## 🛠️ Skills

### Skills اختصاصی — `.roo/skills-{slug}/{skill}/SKILL.md`

| Mode | Skill | کاربرد |
|------|-------|--------|
| orchestrator | `task-decomposition` | شکستن درخواست به وظایف وابسته و واگذاری به Mode درست |
| planner | `plan-creation` | تبدیل نیازمندی به پلن Markdown با معیار پذیرش |
| researcher | `root-cause-analysis` | بررسی ساختاریافته با شواهد و سطوح اطمینان |
| architect | `architecture-design` | سند طراحی با گزینه‌ها، trade-off، نمودار و ADR |
| wordpress | `theme-development` | توسعه قالب با سلسله‌مراتب صحیح و escape کامل |
| wordpress | `plugin-development` | توسعه افزونه مطابق WPCS و امنیت |
| developer | `bug-fixing` | بازتولید، تشخیص، تعمیر حداقلی، تست رگرسیون |
| developer | `feature-implementation` | پیاده‌سازی ویژگی از پلن تا تأیید |
| database | `schema-design` | طراحی اسکیمای نرمال‌شده با ایندکس مناسب |
| database | `safe-migration` | مهاجرت امن، قابل بازگشت و تأییدشده |
| reviewer | `pull-request-review` | بررسی کل PR با verdict قابل اقدام |
| reviewer | `code-review` | دو پاس + یافته‌های اولویت‌بندی‌شده |
| clean-code | `code-hygiene` | بهبود خوانایی بدون تغییر رفتار |
| clean-code | `dead-code-removal` | حذف امن کد مرده با تأیید |
| refactoring | `refactoring-run` | بازسازی گام‌به‌گام با تست سبز در هر گام |
| coding-standards | `standards-audit` | ممیزی استاندارد با گزارش گروهی |
| debugger | `error-diagnosis` | تشخیص از علامت تا علت ریشه |
| debugger | `fix-verification` | تعمیر حداقلی + اثبات با تأیید |
| testing | `unit-test-writing` | تست واحد با الگوی AAA |
| testing | `integration-test-writing` | تست یکپارچه‌سازی اجزا |
| security | `vulnerability-scan` | اسکن کلاس‌های آسیب‌پذیری با شواهد |
| security | `auth-review` | بررسی احراز هویت و مجوز سرتاسری |
| optimizer | `performance-audit` | یافتن گلوگاه با اندازه‌گیری |
| optimizer | `query-optimization` | بهینه‌سازی کوئری با query plan |
| knowledge | `documentation-writing` | مستندسازی دقیق و قابل اسکن |
| knowledge | `code-explanation` | توضیح کد با شواهد file:line |
| release | `version-bumping` | تعیین و اعمال نسخه بعدی |
| release | `changelog-generation` | چنج‌لاگ دقیق از تاریخچه واقعی |

**۲۸ اسکیل در مجموع** — هر اسکیل فقط توانایی‌های همان نقش را دارد.

---

## ⚙️ نمونه‌ای از Mode در `.roomodes`

```yaml
- slug: reviewer
  name: 🔍 Reviewer
  description: Senior code reviewer focused on quality, security and correctness
  roleDefinition: |-
    You are a senior code reviewer with 10+ years of experience...
    Limitations:
    - Never write or edit code
    - Never run commands of any kind — review is based on reading
  groups:
    - read
    - mcp
  whenToUse: |-
    Use the Reviewer for any review request:
    - "review this code"
    - "review the pull request"
  customInstructions: |-
    ## Review Checklist
    1. Correctness...
  fileRegex: "(?!.*(\\.env|...))^.*$"
```

---

## 🚀 نصب و استفاده

1. **`.roomodes`** را در ریشه پروژه قرار دهید (به git اضافه شود).
2. پوشه **`.roo/`** را همراه با آن کپی کنید (Rules و Skills).
3. در zooCode Mode موردنظر را از منوی انتخاب Mode برگزینید.
4. Rules به‌صورت خودکار بارگذاری می‌شوند؛ Skills هنگام نیاز کشف می‌شوند.

### نکات
- اولویت بارگذاری: `Project Mode Rules > Project Rules > Global Mode > Global` (همین ساختار برای Skills).
- Mode پروژه، نسخه سراسری هم‌نام را کاملاً override می‌کند (بدون ادغام).
- همه slugها با الگوی `/^[a-zA-Z0-9-]+$/` مطابقت دارند و نام پوشه‌های `rules-{slug}` و `skills-{slug}` دقیقاً با slug هر Mode یکی است.

---

## 🔧 توسعه پکیج

### افزودن Mode جدید
1. یک بلوک در `.roomodes` اضافه کنید (slug یکتا، name، description، roleDefinition، groups حداقلی، whenToUse، fileRegex).
2. پوشه `.roo/rules-{slug}/` با قوانین یک‌مسئولیتی بسازید.
3. پوشه `.roo/skills-{slug}/{skill}/SKILL.md` با frontmatter معتبر (`name`, `description`) بسازید.
4. اگر قانونی مشترک است، آن را به `.roo/rules/` اضافه کنید نه به Mode خاص.

### تغییر یک Rule/Skill
- هر Rule فقط یک مسئولیت دارد: با تغییر هدف، فایل را جدا یا ترکیب نکنید.
- مهارت‌ها kebab-case و حداکثر ۶۴ کاراکتر؛ frontmatter شامل `name` و `description` اجباری است.

---

*Last Updated: 2026-08-11*
