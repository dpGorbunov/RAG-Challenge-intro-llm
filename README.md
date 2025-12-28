# RAG Challenge - Test Solution

Advanced RAG система для [ITMO LLM Course RAG Challenge](https://github.com/irtez/ITMO-LLM-Course-RAG-Challenge).

## Архитектура

| Компонент | Реализация |
|-----------|------------|
| **Embeddings** | Google Gemini (`gemini-embedding-001`) |
| **LLM** | GPT-4o-mini / DeepSeek / Claude (через OpenRouter) |
| **Search** | Hybrid: Dense (FAISS) + BM25, alpha=0.5 |
| **Reranker** | `BAAI/bge-reranker-v2-m3` |
| **Agent** | LangGraph ReAct |

## Инструменты агента

- `rag_search(query)` - семантический поиск с reranking (15 чанков)
- `grep(pattern)` - точный поиск по ключевым словам (10 чанков)
- `get_neighbors(chunk_id, window)` - получение контекста вокруг чанка
- `read_chunks(chunk_ids)` - чтение конкретных чанков по ID

## Запуск

1. Скачать документы:
```bash
wget "https://huggingface.co/datasets/irtez/ITMO-LLM-RAG-test/resolve/main/questions_data.zip"
unzip questions_data.zip
```

2. Создать `.env`:
```
OPENROUTER_API_KEY=...
GOOGLE_API_KEY=...
ANTHROPIC_API_KEY=...
```

3. Запустить `advanced_rag.ipynb`

## Структура

```
test/
├── advanced_rag.ipynb    # Основной ноутбук
├── questions_data/       # 245 документов (скачать отдельно)
├── data/                 # Результаты (индексы, ответы, логи)
└── .env                  # API ключи (не в git)
```

## Особенности

- Поддержка `.html` и `.txt` документов
- Полное логирование рассуждений агента
- Детекция false premise вопросов
- Multi-hop reasoning для сложных вопросов
