# Детектор фейковых новостей: бинарная классификация твитов

> Binary classification of tweets as **rumour / non-rumour** on the PHEME dataset — full ML pipeline: EDA → preprocessing → vectorization → 4 models → comparison.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange) ![License](https://img.shields.io/badge/License-MIT-green)

---

## Описание проекта

Проект решает задачу **бинарной классификации твитов** на два класса:
- `1` — rumour (слух / потенциально ложное сообщение)
- `0` — non-rumour (достоверное сообщение)

На датасете [PHEME](https://figshare.com/articles/dataset/PHEME_dataset_for_Rumour_Detection_and_Veracity_Classification/6392078) (5 новостных событий, 5 790 твитов после дедупликации) реализован полный цикл: разведочный анализ данных → препроцессинг → векторизация → обучение и сравнение 4 классических ML-моделей.

Нетривиальная сторона задачи - **topic leakage**: соотношение rumour/non-rumour сильно варьируется по событиям (от 22% rumour в charliehebdo до 53% в ottawashooting), и в тексте встречается много прямых указаний на конкретные события, поэтому разбивка train/test проводится со стратификацией по паре `(event, label)` и маскировкой слов-спойлеров, что уменьшает утечку тематического контекста в метрики.

---

## Данные

| Параметр | Значение |
|----------|----------|
| Источник | [PHEME dataset (Figshare)](https://figshare.com/articles/dataset/PHEME_dataset_for_Rumour_Detection_and_Veracity_Classification/6392078) |
| Всего твитов | 5 790 (после удаления 12 дубликатов) |
| non-rumour (0) | 3 821 (66.0%) |
| rumour (1) | 1 969 (34.0%) |
| События | charliehebdo, ferguson, germanwings-crash, ottawashooting, sydneysiege |

Как скачать датасет — см. [`data/README.md`](data/README.md).

---

## Подход

**Препроцессинг:**
- Приведение к нижнему регистру, удаление URLs, упоминаний, хэштегов
- Маскирование: `@mention` → `mentiontoken`, `http://...` → `urltoken`, названия событий → `eventtoken`, числа → `numtoken`
- Лемматизация через `spaCy` (модель `en_core_web_sm`)
- Удаление стоп-слов и пунктуации

**Векторизация (4 варианта):**
- BoW unigram / BoW bigram
- TF-IDF unigram / TF-IDF bigram

**Модели:**
- Naive Bayes (MultinomialNB) — подбор `alpha` через GridSearchCV
- Logistic Regression — подбор `C`, `penalty` через GridSearchCV, `class_weight="balanced"`
- SVM (LinearSVC) — подбор `C` через GridSearchCV, `class_weight="balanced"`
- Random Forest — подбор `n_estimators`, `max_depth`, `min_samples_leaf`, `class_weight="balanced_subsample"`

Все модели оцениваются по **F1** (основная метрика) с 5-fold StratifiedKFold.

---

## Результаты

| Модель | Лучшая векторизация | Accuracy | Precision | Recall | **F1** |
|--------|---------------------|----------|-----------|--------|--------|
| **Naive Bayes** | TF-IDF bigram | **0.867** | **0.808** | 0.799 | **0.804** |
| SVM | BoW bigram | 0.854 | 0.785 | 0.787 | 0.786 |
| Random Forest | BoW unigram | 0.852 | 0.788 | 0.774 | 0.781 |
| Logistic Regression | BoW bigram | 0.847 | 0.771 | 0.784 | 0.777 |

Лучшая модель — **Naive Bayes + TF-IDF bigram** (F1 = 0.804, Accuracy = 0.867).

> Линейные модели ожидаемо превзошли Random Forest на разреженных BoW/TF-IDF признаках. Naive Bayes показал наилучший результат благодаря эффективной работе с частотными bigram-паттернами при небольшом объёме данных.

### Сравнение моделей

![Сравнение моделей по метрикам](images/model_comparison.png)

### Confusion Matrix — Naive Bayes (лучшая модель)

![Confusion Matrix Naive Bayes](images/confusion_matrix_naive_bayes.png)

---

## Быстрый старт

```bash
# 1. Клонировать репозиторий
git clone https://github.com/kikopotniak/tweet-rumour-classification.git
cd tweet-rumour-classification

# 2. Создать и активировать виртуальное окружение
python -m venv .venv
source .venv/bin/activate          # Linux / macOS
# .venv\Scripts\activate           # Windows

# 3. Установить зависимости
pip install -r requirements.txt

# 4. Скачать модель spaCy
python -m spacy download en_core_web_sm

# 5. Скачать датасет (см. data/README.md) и распаковать в data/pheme-rnr-dataset/

# 6. Запускать ноутбуки по порядку
jupyter notebook
```

---

## Структура проекта

```
tweet-rumour-classification/
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── data/
│   ├── README.md                        # инструкция по скачиванию датасета
│   └── processed/                       # генерируется автоматически при запуске
│       ├── sources_df.csv               # результат 01_eda
│       ├── train_df.csv                 # результат 02_preprocessing
│       └── test_df.csv
├── notebooks/
│   ├── 01_eda.ipynb                     # загрузка данных, EDA
│   ├── 02_preprocessing.ipynb           # очистка текста, лемматизация, split
│   └── 03_models.ipynb                  # векторизация, 4 модели, сравнение
└── images/                              # графики для README
```

---

## Стек

- Python 3.10+
- pandas, numpy
- scikit-learn
- spaCy (`en_core_web_sm`)
- matplotlib, seaborn
- wordcloud
- tqdm

---

## Автор

**Александр Зноев** — [GitHub](https://github.com/kikopotniak)
