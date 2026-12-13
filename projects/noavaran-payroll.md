# Noavaran — Human Resources & Payroll Management

**Python Desktop Software · Tkinter · SQLite · Payroll Workflow Automation**

[Back to portfolio](../README.md)

![Noavaran static interface preview using fictional sample records](../assets/noavaran/payroll-dashboard-preview.svg)

![Noavaran payroll workflow overview — a portfolio graphic, not an application screenshot](../assets/noavaran/payroll-overview.svg)

## Overview

Noavaran is a Persian-first Windows desktop application for employee records and periodic payroll administration. The reviewed source package is version **1.0.3** and uses Tkinter for the interface and SQLite for local data storage.

## Main capabilities

- Create, search, update, activate/deactivate, and manage employee records.
- Store employee photographs in the application's own data directory.
- Protect administrator credentials with PBKDF2-HMAC-SHA256 password hashing.
- Maintain employee and payroll records in SQLite, with unique personnel codes and foreign-key constraints.
- Calculate configurable base pay, allowances, overtime, night work, holiday work, missions, absence deductions, insurance, manual tax, advances, and other deductions.
- Keep one payroll record per employee and period; recalculation updates the existing period record rather than creating a duplicate.
- Export Persian PDF payslips and right-to-left Excel reports.
- Create ZIP backups containing the database and employee images.
- Record key actions in an activity log.

## Technical stack

Python · Tkinter · SQLite · Decimal-based payroll calculations · openpyxl · ReportLab · arabic-reshaper · python-bidi · PyInstaller

## Verification and release status

- The source package includes separate payroll and database tests.
- **14 automated tests passed** when the supplied 1.0.3 source archive was checked in the review environment.
- Python source compilation also completed successfully.
- The package includes a Windows EXE build script and a GitHub Actions workflow definition.
- A Windows EXE was **not** built or tested in the review environment. A real Windows build and UI acceptance test remain necessary before presenting an executable as release-ready.

## Important payroll/legal limitation

The calculation rates and default amounts are examples and are configurable. The current version does not claim automatic compliance with current Iranian labour, tax, or social-security rules. Tax is entered as a manual amount per payslip; a progressive tax engine is not implemented. Before production payroll use, the applicable year's rates, taxable/insurable items, contracts, and company policy must be checked by a qualified payroll/accounting professional.

## Demo and source

**Public preview:** static interface preview with fictional sample records, plus a workflow graphic and this technical case study. The interface preview is a portfolio illustration based on implemented screens; it is not a screenshot of a live running Windows application.  
**Live demo:** no public interactive deployment is currently verified.  
**Source:** original source package is kept privately; no Python files, database, employee records, or executable are published here.

## فارسی

نوآوران یک نرم‌افزار دسکتاپ فارسی برای مدیریت پرونده کارکنان و فرایند حقوق‌ودستمزد است. نسخهٔ بررسی‌شده ۱.۰.۳ با Python و Tkinter ساخته شده و از SQLite برای نگهداری اطلاعات استفاده می‌کند.

قابلیت‌ها شامل ثبت و جست‌وجو و ویرایش کارکنان، نگهداری تصویر پرسنلی، رمزنگاری رمز مدیر با PBKDF2، محاسبه حقوق و مزایا و اضافه‌کاری و کسورات، ذخیره فیش هر ماه، خروجی PDF و Excel، پشتیبان‌گیری ZIP و ثبت رویدادهای مهم است.

**آزمون:** ۱۴ تست خودکار روی سورس موجود در محیط بررسی موفق شد و کامپایل فایل‌های Python نیز خطایی نداشت. بااین‌حال ساخت و اجرای EXE روی Windows واقعی هنوز تأیید نشده است.

**محدودیت مهم:** نرخ‌ها و مبالغ پیش‌فرض نمونه و قابل تنظیم‌اند؛ مالیات به‌صورت مبلغ دستی وارد می‌شود و موتور پلکانی مالیات وجود ندارد. این نسخه ادعای انطباق خودکار با آخرین قوانین کار، مالیات یا بیمه ندارد. پیش از استفاده واقعی باید قواعد سال جاری توسط مسئول حقوق‌ودستمزد یا مشاور واجد صلاحیت بررسی شوند.

**راهکار مشابه:** طراحی نرم‌افزارهای منابع انسانی، پرونده پرسنلی، محاسبات پرداخت، گزارش‌گیری و اتوماسیون اداری متناسب با فرایند هر سازمان.
