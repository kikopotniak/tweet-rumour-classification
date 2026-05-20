# Данные

## PHEME Dataset

Проект использует датасет **PHEME** для обнаружения слухов в Twitter.

- **Источник:** [Figshare — PHEME dataset for Rumour Detection and Veracity Classification](https://figshare.com/articles/dataset/PHEME_dataset_for_Rumour_Detection_and_Veracity_Classification/6392078)
- **Авторы:** Zubiaga et al., 2016
- **Лицензия:** [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)

## Как скачать

1. Перейти по [ссылке на Figshare](https://figshare.com/articles/dataset/PHEME_dataset_for_Rumour_Detection_and_Veracity_Classification/6392078)
2. Нажать **Download** → скачать архив `pheme-rnr-dataset.tar.bz2`
3. Распаковать архив в папку `data/`:

```bash
cd data/
tar -xjf pheme-rnr-dataset.tar.bz2
```

После распаковки структура должна выглядеть так:

```
data/
└── pheme-rnr-dataset/
    ├── charliehebdo/
    │   ├── rumours/
    │   └── non-rumours/
    ├── ferguson/
    ├── germanwings-crash/
    ├── ottawashooting/
    └── sydneysiege/
```

## Описание датасета

| Параметр | Значение |
|----------|----------|
| Событий | 5 (charliehebdo, ferguson, germanwings-crash, ottawashooting, sydneysiege) |
| Всего твитов (source tweets) | 5 802 (5 790 после дедупликации) |
| non-rumour (0) | 3 821 (66.0%) |
| rumour (1) | 1 969 (34.0%) |

Каждое событие содержит подпапки `rumours/` и `non-rumours/`, внутри которых для каждого твита есть:
- `source-tweet/<tweet_id>.json` — исходный твит
- `reactions/<tweet_id>.json` — реакции (ответы) пользователей

В проекте используются только **source tweets**.
