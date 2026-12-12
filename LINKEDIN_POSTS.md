# LinkedIn Post Drafts

Portfolio: https://github.com/pouyamirzaei666-cyber/pouya-mirzaei-portfolio

## 1. Customer Segmentation

How can raw customer data become useful business segments?

I built an end-to-end customer segmentation workflow using Python and unsupervised machine learning. It processes 428 sample customer records across 10 behavioral and transactional features, compares K-Means cluster counts, and selects a five-cluster solution using silhouette score and a minimum cluster-size constraint.

The selected solution achieved a silhouette score of 0.4168. PCA is used to visualize the groups, while clustering is performed in the full standardized feature space. The project includes a reusable pipeline, Streamlit dashboard, FastAPI service, notebook, and automated tests.

These are descriptive segments, not churn or profitability predictions. Business value needs to be validated with outcome data.

I can build similar customer-analytics workflows around a company's own data and objectives.

#MachineLearning #DataScience #CustomerAnalytics #Python

## 2. Sonora — Music Discovery

I built Sonora, a content-based music-discovery prototype. It represents tracks using nine numerical audio features, standardizes them, and retrieves nearby tracks with a nearest-neighbor search.

The project combines data cleaning, feature engineering, exploratory clustering, a Streamlit interface, and an optional FastAPI service.

Numerical feature proximity is not the same as a listener's subjective perception of musical similarity. Human evaluation is still needed before making quality or accuracy claims. Sonora is independent and is not affiliated with Spotify.

I can develop similar recommendation and similarity-search systems for product catalogues and content libraries.

#RecommendationSystems #MachineLearning #Python #FastAPI

## 3. Rahfaraz

A productivity application is more than a collection of screens. Calendar behavior, data persistence, responsive layout, and release quality matter just as much.

Rahfaraz is a Persian RTL productivity platform covering goals, habits, weekly planning, personal finance, and progress reports, with Android and Windows builds.

In the checked 3.3.3 RC9.1 workflow on 12 December 2026, regression checks, Windows EXE build, and Android QA APK build completed successfully. The signed release package job was skipped, so this is a QA milestone—not a store release.

#SoftwareEngineering #Android #QualityAssurance #GitHubActions

## 4. Banaava

Building management often involves scattered spreadsheets, manual charge calculations, payment records, and maintenance requests.

Banaava brings units, residents, recurring charges, payments, expenses, maintenance requests, monthly reports, CSV export, and backups into one local-first application.

The documented 0.3.5 report records 37 passing automated tests. Core data is stored locally in SQLite. SMS recipients and text are prepared in Android's messaging app for the manager to review and send. Cloud sync and automatic background SMS are not claimed features.

#BusinessSoftware #Python #SQLite #Android

## 5. Workout Calorie Estimator

I developed a regression-based workout calorie estimator using Python. The project compares regression models, analyzes prediction errors across workout types, examines feature importance, and exposes a Streamlit interface with an optional FastAPI endpoint.

The reported test metrics were MAE 30.27 calories, RMSE 40.57, and R² 0.980. The test split was viewed during model comparison and feature-importance analysis, so these figures are exploratory and may be optimistic. A new untouched holdout set is needed for a stronger final evaluation.

The model estimates recorded dataset values; it does not directly measure actual energy expenditure.

#Regression #PredictiveAnalytics #MachineLearning #Python

## 6. SuccessMoments — Android QA

Reliable mobile releases require repeatable checks, not just a successful build.

For SuccessMoments Royal Dark 3.3.1 RC6, the QA preparation documented checks for core flows, UI regression, storage migration, sharing, responsive layout, and Jalali date conversion.

The validation report records 28/28 core-flow checks, 26/26 UI regression checks, 15/15 storage checks, 17/17 sharing checks, and 13/13 header-layout checks. It also reports 73,414 Jalali date conversions without a mismatch.

The latest checked build completed successfully on 9 December 2026. Real-device and store-release validation remain separate requirements.

#Android #QA #SoftwareTesting #GitHubActions

## معرفی کلی — فارسی

در پروژه‌هایم روی یادگیری ماشین کاربردی، تحلیل داده و توسعه نرم‌افزار کار کرده‌ام؛ از بخش‌بندی مشتری و سیستم پیشنهاد موسیقی تا مدل‌های رگرسیون و اپلیکیشن‌های اندروید و ویندوز.

تمرکز من فقط اجرای مدل نیست؛ آماده‌سازی داده، ارزیابی، تست، API، قابلیت بازتولید و بیان محدودیت‌های فنی نیز بخش مهم کار هستند.

برای همکاری در تحلیل داده، نمونه‌سازی مدل‌های ML، سیستم‌های پیشنهاددهنده، داشبوردهای مدیریتی و توسعه نرم‌افزار اختصاصی آماده گفت‌وگو هستم.

#Python #یادگیری_ماشین #تحلیل_داده #توسعه_نرم_افزار
