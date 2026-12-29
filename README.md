# Граф навыков Java-разработчиков

[Ноутбук с результатами](skills_graph.ipynb) содержит разделы 1–8 и эксперимент для 5, 10, 15 и 20 пар. 

По 10 парам восстановлены 2 из 10 троек (20 %). Для восстановления всех десяти нужны первые 20 пар.

## Запуск

```bash
uv sync --locked
uv run --locked jupyter lab skills_graph.ipynb
```

## Данные

Полные файлы в `data/` скопированы из [результатов MapReduce по ДЗ 3](https://github.com/Artemmeteo/mapreduce-sandbox/tree/1dd4505486d58f238dacf2c77fd1867560bd6184/results/mapreduce). В ноутбук встроены первые 20 пар из `counts_k2.csv` и первые 10 троек из `counts_k3.csv`, чтобы его можно было запускать отдельно от репозитория.
