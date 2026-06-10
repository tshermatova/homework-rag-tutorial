# Submission

## Ссылка на репозиторий с заданием

- Repo URL: https://github.com/tshermatova/rag-homework-movies

## Автор

- ФИО / ник: Тансулуу Шерматова / tshermatova

## Комментарий

- Реализован полный RAG pipeline на данных Wikipedia Movie Plots (Kaggle)
- Данные: 998 фильмов, ~7900 чанков
- Улучшения:
  1. RecursiveCharacterTextSplitter (LangChain) вместо кастомного chunker
  2. Метаданные фильмов (год, режиссёр) в UI и ответе
  3. 1000+ записей в датасете
- Тесты: 11 тестов pytest green
- Demo-вопросы: "space astronauts", "prison escape", "love romance wedding" (positive), "quantum physics biology" (negative)
