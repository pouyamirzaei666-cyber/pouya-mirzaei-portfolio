# Banaava — Local-First Building Management

**Business Software · Android · Python · SQLite**

[Portfolio home](../README.md)

A Persian building-management application that organizes units, residents, recurring charges, payments, expenses, maintenance requests, and financial summaries.

![Banaava local-first operations workflow — a portfolio diagram, not an app screenshot](../assets/banaava/operations-workflow.svg)

## Key capabilities

- Units and resident records.
- Periodic charges with duplicate prevention.
- Full and partial payments, expenses, and cash-balance calculation.
- Monthly Persian-calendar reports and debtor summaries.
- Maintenance requests, CSV export, SQLite backup.
- Preparing group SMS recipients and message text in the Android messaging app.

**Technical stack:** Python, Flet, SQLite, Android packaging, CSV, automated tests, GitHub Actions.

## Verified status and limitations

The documented **0.3.5** test report records **37 passing automated tests**. The latest checked Android build workflow completed successfully on **27 November 2026**.

Core records are stored locally. Live cloud synchronization is not available in this version. SMS is prepared in the Android messaging app and must be reviewed and sent by the manager; automatic background SMS delivery is not claimed.

**Media status:** the public image is a workflow diagram based on documented capabilities, not a screen capture. Real Android app screenshots still need to be captured.  
**Demo:** no verified public interactive demo.  
**Source:** private repository.

### فارسی

بناوا نرم‌افزار فارسی مدیریت ساختمان است و واحدها، ساکنین، شارژ دوره‌ای، پرداخت‌ها، هزینه‌ها، درخواست تعمیر، گزارش مالی و پشتیبان‌گیری را یکپارچه می‌کند.

گزارش نسخه ۰.۳.۵ شامل ۳۷ تست خودکار موفق است. داده‌ها در SQLite محلی ذخیره می‌شوند؛ همگام‌سازی ابری زنده وجود ندارد و پیامک پس از آماده‌سازی در برنامه پیامک اندروید باید توسط مدیر بازبینی و ارسال شود.

برای ویترین عمومی هنوز باید از صفحات واقعی برنامه با داده آزمایشی اسکرین‌شات گرفته شود.
