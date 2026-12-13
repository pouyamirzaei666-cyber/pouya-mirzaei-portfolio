# Sonora — Content-Based Music Discovery

**Recommendation Systems · Feature Engineering · Similarity Search**

[Portfolio home](../README.md)

Sonora is an independent music-discovery prototype. Given a selected track, it retrieves tracks with nearby numerical audio-feature profiles.

![Feature-based retrieval architecture and nine input features](../assets/sonora/feature-retrieval.svg)

![Sonora project cover](../assets/sonora/cover.png)
![Recommendation workflow](../assets/sonora/pipeline.png)

## Implementation

- Data cleaning, missing-value handling, and duplicate-track removal.
- A reproducible 12,000-track modeling sample.
- Nine audio features: danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness, valence, and tempo.
- StandardScaler and NearestNeighbors with Euclidean distance.
- DBSCAN for exploratory analysis only, not for recommendation ranking.
- Streamlit interface, optional FastAPI endpoints, notebook, and unit tests.

**Stack:** Python, Pandas, NumPy, Scikit-learn, StandardScaler, NearestNeighbors, DBSCAN, Streamlit, FastAPI.

**Interpretation:** distance measures numerical feature proximity. It is not a probability that someone will like a song. The system does not directly analyze raw audio, lyrics, melody, genre, or listening history. Human evaluation and ranking benchmarks are still needed.

**Dataset:** project documents attribute the dataset to “Top Spotify Songs in 73 Countries (Daily Updated)” by asaniczka under ODC-By terms. Attribution must be preserved when redistributing permitted derivatives. The full raw dataset is not included here.

**Brand note:** Sonora is independent and is not affiliated with Spotify.

**Demo:** public cover and workflow only; no verified live deployment.  
**Source:** private repository.

### فارسی

Sonora با تحلیل ۹ ویژگی عددی صوتی، آهنگ‌هایی را پیدا می‌کند که بردار ویژگی آن‌ها به قطعه انتخاب‌شده نزدیک‌تر است. استانداردسازی ویژگی‌ها با StandardScaler و بازیابی با NearestNeighbors انجام می‌شود. DBSCAN فقط برای تحلیل اکتشافی استفاده شده است.

این سیستم سلیقه شنونده را مستقیماً نمی‌فهمد و کیفیت پیشنهادها هنوز با ارزیابی انسانی سنجیده نشده است. همین الگو را می‌توان برای پیشنهاد محصول، محتوا و جست‌وجوی موارد مشابه پیاده‌سازی کرد.
