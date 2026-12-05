# Практическая работа №2 — работа с LLM через API

**Студент:** Архангельский Данила Андреевич  
**Группа:** ИСТ-05  
**Вариант:** 01, 15 заявок из `data/rental_01.csv`

- [`llm_work.ipynb`](llm_work.ipynb) — ноутбук с базовым промптом, few-shot, проверкой JSON и сохранённым выводом.
- [`results_01_qwen.json`](results_01_qwen.json) — исходные ответы трёх запросов для каждой из 15 заявок, результат валидации, эталон и метрики.
- [`results_01_qwen.csv`](results_01_qwen.csv) — те же ответы в табличном виде.
- [`gold_fields_01.csv`](gold_fields_01.csv) — ручная разметка для сравнения.
- [`reflection2.md`](reflection2.md) — рефлексия и разбор ошибок.

## Измеренные результаты

| Показатель | Результат |
|---|---:|
| Базовый промпт | 12 из 15, 80,0% |
| Few-shot | 14 из 15, 93,3% |
| Корректный JSON | 15 из 15 |
| Средняя точность по пяти полям | 86,7% |
| Взрослые / дети / дата / ночи / цена | 11 / 15 / 15 / 9 / 15 из 15 |

## Воспроизведение

```bash
python -m pip install -r requirements.txt
jupyter notebook llm_work.ipynb
```

При запуске без ключа ноутбук считывает сохранённые ответы и пересчитывает метрики. Новый прогон через GigaChat-2 запускается при заданном `GIGA_KEY` в локальном `.env`, результаты сохраняются отдельно в `results_01_gigachat.json` и `results_01_gigachat.csv`.

Workflow [Recalculate Qwen results](.github/workflows/qwen-replay.yml) выполняет ноутбук на сохранённых ответах без ключей и загружает выполненный ноутбук в артефакт `qwen-replay-variant-01`.

В GitHub Actions тот же прогон запускается через workflow [GigaChat practical run](.github/workflows/gigachat.yml). Он читает секрет Actions `GIGA_KEY` или `GIGACHAT_CREDENTIALS` и сообщает об ошибке, если оба недоступны. После проверки 45 ответов ноутбук и обе таблицы сохраняются в артефакт `gigachat-variant-01`.

Для повторения прогона Qwen используйте `llama-server` из [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b6800) и [GGUF Q4_K_M модели Qwen3-4B-Instruct-2507](https://huggingface.co/unsloth/Qwen3-4B-Instruct-2507-GGUF). Запустите модель на локальном API:

```bash
llama-server -m Qwen3-4B-Instruct-2507-Q4_K_M.gguf --host 127.0.0.1 --port 15002 --alias Qwen3-4B-Instruct-2507 --ctx-size 2048 -np 1
LLM_API_BASE=http://127.0.0.1:15002/v1 jupyter notebook llm_work.ipynb
```

Сохранённый прогон Qwen выполнен с температурой 0. SHA-256 файла модели `3605803b982cb64aead44f6c1b2ae36e3acdb41d8e46c8a94c6533bc4c67e597`. Для каждого поля точность проверяется по 15 заявкам. Ответы с ошибкой формата считаются неверными. Свободный текст `remarks` сохраняется вместе с ответами и оценивается отдельно от пяти формализованных полей.
