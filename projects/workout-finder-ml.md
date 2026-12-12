# Workout Finder ML — Exercise Catalogue Search

**Information Retrieval · TF-IDF · Recommendation-style Search · Streamlit · FastAPI**

[Back to portfolio](../README.md)

![Workout Finder ML search workflow — a portfolio graphic, not an application screenshot](../assets/workout-finder/workout-finder-overview.svg)

## Overview

Workout Finder is an exercise-catalogue search prototype. Users can apply exact filters for target muscle/body part, equipment, and experience level; an optional text query then ranks the remaining catalogue entries.

## Retrieval design

- Exact metadata filters are hard constraints for the selected body part, equipment, and level.
- Word TF-IDF uses word unigrams and bigrams.
- Character TF-IDF uses character n-grams to better handle spelling and word-form variation.
- The hybrid ranking score is **0.65 × word cosine similarity + 0.35 × character cosine similarity**.
- A FastAPI service exposes search endpoints; a Streamlit interface supports manual search, CSV batch search, result tables, and CSV export.

## Offline evaluation

The documented benchmark uses a grouped 80/20 split by normalized exercise title to reduce duplicate-title leakage. It evaluates **582 held-out queries** using a metadata-derived relevance proxy—not human judgments.

| Hybrid text-ranking metric | Reported value |
|---|---:|
| Precision@10 for same body part | 0.5533 |
| Recall@10 for same body part | 0.0349 |
| MRR@10 for same body part | 0.7601 |
| nDCG@10 using metadata proxy | 0.4449 |

The hybrid ranker has the highest nDCG among the tested text-only methods in this run, but its gain over Word TF-IDF is small (about 0.0031). The available experiment does not establish statistical significance or user-perceived improvement.

## Technical stack

Python · Pandas · Scikit-learn · TF-IDF · Cosine Similarity · FastAPI · Streamlit · GroupShuffleSplit · Ranking Metrics

## Limitations and responsible use

- The similarity score is a lexical relevance signal, not biomechanical equivalence, exercise safety, effectiveness, or medical suitability.
- The catalogue and metadata do not replace qualified exercise-professional review.
- Relevance labels are approximated from catalogue metadata; there is no human-annotated query benchmark yet.
- The source dataset contains 2,918 raw rows; the documented training output contains 2,909 cleaned catalogue entries.
- The dataset's redistribution licence was not conclusively verified. The raw CSV is not included in this public portfolio.

## Demo and source

**Public preview:** workflow graphic and evaluation summary.  
**Live demo:** no public deployment is currently verified.  
**Source and UI screenshots:** not currently part of the connected public/private GitHub repository set; this page is based on the available README, evaluation report, and Persian notebook documentation.

## فارسی

Workout Finder یک نمونهٔ سیستم جست‌وجوی کاتالوگ حرکات ورزشی است. کاربر ابتدا عضلهٔ هدف، وسیله و سطح تجربه را به‌صورت فیلتر دقیق انتخاب می‌کند؛ سپس در صورت واردکردن عبارت متنی، نتایج با روش‌های TF-IDF رتبه‌بندی می‌شوند.

رتبه‌بندی ترکیبی از ۶۵٪ شباهت Word TF-IDF و ۳۵٪ شباهت Character TF-IDF استفاده می‌کند. رابط Streamlit و API مبتنی بر FastAPI برای جست‌وجوی تکی و دسته‌ای مستند شده‌اند.

ارزیابی مستند شامل ۵۸۲ پرس‌وجوی نگه‌داشته‌شده است؛ اما ارتباط نتایج با یک معیار جانشین مبتنی بر فراداده سنجیده شده، نه قضاوت انسانی. به همین دلیل معیارها را نباید دقت واقعی یا رضایت کاربر معرفی کرد.

این پروژه ابزار تشخیص پزشکی، سنجش ریسک آسیب یا تجویز برنامه تمرینی نیست. مجوز بازتوزیع فایل خام دیتاست نیز قطعی نشده و فایل داده در این ویترین منتشر نمی‌شود.
