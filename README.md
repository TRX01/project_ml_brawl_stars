# Brawl Stars ML

Прогноз вероятности победы команды 0 в матче 3×3. Прогноз делается после выбора бойцов и до начала боя.

- [Этап 2: EDA, аномалии и baseline](notebooks/01_eda.ipynb).
- [Этап 3: признаки и сравнение моделей](notebooks/02_model_selection.ipynb), [отчёт об экспериментах](reports/03_experiments.pdf).

## Запуск этапа 3

Из корня репозитория:

```bash
uv sync --locked --python 3.13
uv run --locked jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=900 notebooks/02_model_selection.ipynb
```

Первая команда устанавливает зависимости из `uv.lock`, вторая выполняет ноутбук и сохраняет выводы. В VS Code можно выбрать ядро из `.venv` и выполнить все ячейки. При первом запуске ноутбук скачает `raw_battlelogs.csv` из [датасета на Kaggle](https://www.kaggle.com/datasets/robguilarr/brawl-stars-logs-and-metadata-2023/versions/1). Если файл уже есть, положите его в `data/`.
