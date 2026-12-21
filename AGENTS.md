# AGENTS.md — دانش این مخزن

## ساختار
- تک‌فایل `worker-src.js` (~3.8MB): کد ورکر Cloudflare + کل HTML/CSS/JS سمت مرورگر داخل یک template literal.
- `server.js`: مترجم Node.js (KV→Redis یا RAM، Durable Object→Map، WebSocket→ws).
- `npm install` لازم است (`ws`, `ioredis`). اجرا: `PORT=3100 node server.js`. بدون `REDIS_URL` حالت RAM است (با هر ری‌استارت داده پاک می‌شود).

## نکته‌ی کلیدی (تله)
کد سمت مرورگر داخل **template literal** است. پس در آن:
- هر `\` در regex باید `\\` نوشته شود (مثل `/\\s*|\\r?\\n/`)، وگرنه در HTML سرو‌شده تبدیل به `s` یا newline می‌شود.
- کد سرور (بیرون از template) با یک `\` معمولی نوشته می‌شود.
- بررسی سریع: صفحه را با `chromium --headless --enable-logging=stderr` باز کنید و خط `Uncaught SyntaxError` را ببینید.

## برگه‌ی آزمون (Exam sheet)
- مولد مشترک Word و PDF: `esExportFactory()` → `ES_X` (سرور) و `ES_X_SRC` (تزریق در مرورگر). هر دو مسیر از `ES_X.buildRows/buildFeedback/buildFoot/cfg` استفاده می‌کنند تا چیدمان یکی بماند.
- سرور: `examSheetWordParts(data)` + `wordResponse(...)`؛ مسیر `/api/teacher/word?type=examsheet&key=...&ans=1` (پارامتر `ans=1` = پاسخنامه).
- مرورگر: `getExamSheetHtmlForExport(keyOnly)` داخل `esExportFactory`-محور؛ چاپ از `esPrintHtml()` (iframe مخفی) انجام می‌شود، نه `window.open`.
- تنظیمات در `esCfg` (`esDefaultCfg`/`esNormCfg`): `showSum`, `sumLabel`, `footText`, `showKey`, `repHead`, `pageNum`, `fb`.
- ردیف‌ها: `esRows` (`type`: tf/blank/mcq/short/desc/custom)، ذخیره در KV با کلید `examsheet:x...`؛ بانک سؤال: `esbank:g<پایه>`.

## تست
- برابری تعداد صفحه‌ی Word و PDF: خروجی `examSheetWordParts` + `wordResponse` را با `chromium --headless --print-to-pdf` چاپ کنید و `/Type /Page` را بشمارید (باید با مسیر PDF یکی باشد).
- UI: با `chrome-remote-interface` روی `chromium --remote-debugging-port=9222` و کوکی `t_auth` (از `POST /api/teacher/login`) قابل تست است.
