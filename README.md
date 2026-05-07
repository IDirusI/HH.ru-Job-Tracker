# hh-ir-system

CLI-инструмент на Python для автоматизации поиска вакансий с hh.ru.

Система получает вакансии через публичный RSS-feed, парсит XML-данные, фильтрует результаты по заданным критериям и сохраняет их в CSV и Markdown.

## Features

- Получение вакансий через RSS-feed hh.ru
- Парсинг XML и структурирование данных
- Фильтрация вакансий по:
  - ключевым словам
  - минимальной зарплате
- Retry-логика при сетевых ошибках
- Экспорт результатов в CSV и Markdown
- Конфигурируемый поиск через YAML

## Tech Stack

- Python 3.13
- httpx
- tenacity
- pyyaml
- python-dotenv
- xml.etree.ElementTree

## Project Structure

```text
.
├── fetcher.py      # загрузка RSS-feed
├── parser.py       # парсинг XML → Vacancy
├── filter.py       # фильтрация вакансий
├── output.py       # экспорт CSV / Markdown
├── models.py       # dataclass-модели
├── main.py         # entry point
├── config.yaml
├── requirements.txt
└── data/
```

## Why RSS instead of API?

С декабря 2025 hh.ru ограничил публичный API для соискателей.
RSS-feed остаётся публичным источником данных без необходимости авторизации.

## Run

```bash
# install dependencies
pip install -r requirements.txt

# configure search
cp .env.example .env

# run
python main.py
```

## Example Output

```text
Found 12 matching vacancies.
Saved results to data/matches/2026-05-07.csv
```

## Planned Features

- SQLite-based deduplication
- Relevance ranking
- ML-based text classification (TF-IDF / scikit-learn)

## Motivation

Проект создаётся как практическое упражнение по работе с внешними источниками данных, обработке текстовой информации и построению простого data-processing pipeline на Python.

