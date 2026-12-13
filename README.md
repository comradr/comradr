# Владимир Рагушин — ИИ-автоматизация и прикладные решения

Внедряю ИИ-инструменты в рабочие процессы: собираю рабочие прототипы (MVP), чат-боты поддержки, n8n-сценарии, MCP-серверы и RAG-системы по документам с проверкой качества (`evals`) и CI в GitHub Actions.

**Связь:** Telegram [@hereatichhow](https://t.me/hereatichhow) · Полная удалёнка (РФ)

---

### Ключевые проекты

| Проект | Что решает | Стек и проверки |
|---|---|---|
| **[support-bot](https://github.com/comradr/support-bot)** | Telegram-бот первой линии поддержки: отвечает строго по базе знаний (BM25), передаёт спорные обращения оператору, защищён от prompt injection | Python · aiogram 3 · Gemini API · 13 тестов · 32 evals (32/32) · CI |
| **[n8n-business-workflows](https://github.com/comradr/n8n-business-workflows)** | 3 готовых n8n-сценария: квалификация лидов в CRM (Bitrix24/amoCRM), еженедельная сводка отзывов и разбор созвонов в задачи | n8n JSON · Webhook/CRM/Telegram · Python-валидатор · 5 тестов · CI |
| **[mcp-ops-server](https://github.com/comradr/mcp-ops-server)** | MCP-сервер (stdio JSON-RPC 2.0) для ИИ-агентов: сверка CSV-накладных (1С/склад), поиск по регламентам и безопасные черновики тикетов | Python · MCP JSON-RPC 2.0 · защита path-traversal · 7 тестов · CI |
| **[doc-rag-assistant](https://github.com/comradr/doc-rag-assistant)** | Локальный RAG-ассистент по корпоративным регламентам (MD/TXT/PDF): гибридный поиск (BM25 + 3-граммы), цитаты и честный отказ без галлюцинаций | Python · Hybrid RAG · Gemini API / Offline · 20 evals (0 галлюцинаций) · CI |
| **[Omega](https://github.com/comradr/Omega)** | Agent Skill для проектирования ИИ-агентов и промпт-систем: требования, контракты субагентов, слепые A/B-оценки и регрессионный валидатор | Agent Skills · Python · Evals · CI |
| **[Teach (Планя)](https://github.com/comradr/Teach)** | Android-планировщик уроков на базе Gemini API с локальным хранением, шаблонами и экспортом в PDF/RTF | Kotlin · Jetpack Compose · Room · Gemini API · CI |

---

### Подход к работе

- **Измеряемое качество вместо «просто подключить ChatGPT»:** разделяю базу знаний, правила маршрутизации, права доступа и генерацию; проверяю поведение на офлайн-наборах (`evals`) и автотестах.
- **Опыт на стыке с бизнесом:** почти 6 лет операционной работы с клиентами, 1С «Розница» и Excel (ВПР, фильтры) — понимаю живые процессы, претензии, сверки и рутину.
