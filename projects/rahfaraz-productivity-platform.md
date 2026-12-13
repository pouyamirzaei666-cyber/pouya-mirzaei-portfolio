# Rahfaraz — Persian Productivity Platform

**Cross-Platform Software · Android · Windows · Product Engineering & QA**

[Portfolio home](../README.md)

Rahfaraz is a Persian right-to-left productivity application for goals, habits, weekly planning, personal finance, and progress reporting.

![Rahfaraz RC11 candidate dashboard — actual application HTML rendered in Chromium for UI regression preview](../assets/rahfaraz/rahfaraz-rc11-ui-preview.webp)

*Screenshot provenance: captured from the RC11 candidate's actual application HTML using Chromium/Playwright at a 1365 × 900 viewport. This is a browser-rendered UI capture, not a photograph or capture from a physical Android device.*

## Product areas

- Goals, daily actions, and habit tracking.
- Weekly planning and Jalali calendar navigation.
- Personal finance and progress reports.
- Android and Windows application delivery.
- First-run onboarding with guided page illustrations captured from the current candidate UI.

## Current repository status

The public repository's latest verified baseline remains **3.3.3 RC10** on the private repository's `main` branch, commit:

`4a76c685ac95aba0101100878b7f4932d19f58e0`

An **RC11 candidate** is available on branch `feat/rc11-real-screen-onboarding-final`, head commit:

`248bb67485cb3c07b2f9bd232413acd7fe1274de`

The candidate is submitted in [PR #4](https://github.com/pouyamirzaei666-cyber/rahfaraz-3.3.2-rc7-qa/pull/4), which remains open and unmerged. Its GitHub Actions run [49105491271](https://github.com/pouyamirzaei666-cyber/rahfaraz-3.3.2-rc7-qa/actions/runs/49105491271) completed successfully for the UI, migration, Jalali, browser, and backend checks, and produced Android debug APK and Windows EXE artifacts. The signed Android release job was skipped; this is not a signed store release or proof of final physical-device acceptance.

The screenshot above is a browser-rendered capture of the actual app UI from this RC11 candidate. It is not presented as an RC10 screenshot or as a physical-device image.

**Technical areas:** HTML, CSS, JavaScript, Android packaging, Windows desktop packaging, GitHub Actions, UI regression, data migration, Jalali date handling.

**Demo:** no verified public interactive demo.  
**Source:** private repository.

### فارسی

ره‌فراز یک نرم‌افزار بهره‌وری فارسی و راست‌چین برای مدیریت هدف‌ها، عادت‌ها، برنامه‌ریزی هفتگی، امور مالی شخصی و گزارش پیشرفت است و برای اندروید و ویندوز توسعه می‌یابد.

تصویر این صفحه از رابط واقعی برنامه در شاخه آزمایشی **RC11** گرفته شده است؛ فایل HTML برنامه با Chromium و Playwright در اندازه ۱۳۶۵ در ۹۰۰ پیکسل اجرا و ثبت شده است. این تصویر اسکرین‌شات مرورگری از محیط واقعی برنامه است، نه عکس از گوشی فیزیکی.

وضعیت تأییدشده شاخه اصلی مخزن خصوصی همچنان **RC10** است. نسخه **RC11** در شاخه آزمایشی `feat/rc11-real-screen-onboarding-final` با کامیت `248bb67485cb3c07b2f9bd232413acd7fe1274de` قرار دارد و PR شماره ۴ هنوز باز و ادغام‌نشده است.

گردش‌کار CI این شاخه با موفقیت تست‌های رابط کاربری، مهاجرت داده، تقویم شمسی و بک‌اند را اجرا کرده و خروجی APK آزمایشی اندروید و EXE ویندوز را ساخته است. ساخت انتشار امضاشده اندروید اجرا نشده؛ بنابراین این وضعیت به معنی انتشار نهایی در فروشگاه یا تأیید نهایی روی دستگاه واقعی نیست.

**سورس اصلی:** مخزن خصوصی.  
**دموی عمومی تعاملی:** در حال حاضر تأیید نشده است.
