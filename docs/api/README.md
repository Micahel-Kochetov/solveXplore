# Xplore API: що бере solveXplore

Джерело: `xplore-api.json` (у репозиторій поки не закомічено, лежить локально в цій папці), OpenAPI 3.0.0, «Consolidated API» v1.4.5, сервер `https://api.xplore.it.com`. Отримано від Michael 16.12.2026 разом з посиланнями на Confluence: «Xplore API Integration» (SCOLLAB/444531307) і «Documentation Space» (SCOLLAB/427232662). Сторінки Confluence ще не прочитані (немає доступу з цієї машини), тож усе нижче спирається лише на OpenAPI-специфікацію.

**Рішення (Michael, 16.12.2026):** solveXplore це інтерфейс до Xplore API. Логіка Xperts виконується на Xplore Platform.

## 1. Карта API на сутності solveXplore

| Сутність solveXplore | API | Що є в специфікації |
|---|---|---|
| Організація | `POST /api/auth/token` (api_key → Bearer access/refresh token), заголовок `X-Tenant-Id` (необов'язковий) | Автентифікація на рівні API-ключа організації. Користувачів, ролей, запрошень в API немає. |
| Xpert | `GET/POST/PATCH/DELETE /api/v1/agents`, `GET /api/v1/agents/templates` | Агент створюється з шаблону: `name`, `templateID`, `temperatureID`, `specInstruction`, `redundancy`. Список агентів: `id`, `name`, `description`, вартість токенів. Шаблон: `name`, `description`, `systemPrompt`, `maxInputTokens`, `maxOutputTokens`, `usePrevMessages`. Аватара, прикладів питань, категорії немає. |
| Повідомлення Xpert | `POST /api/v1/agents/{id}/messages` | Вхід: масив `messages` (`role`, `content`, `attachments`: `base64`, `bucket`, `documentIds`, `vectorStoreIds`, `similarityThreshold`), `inlineFile` (до 1 файлу). Вихід (JSON, один раз): `answer`, `relevantSources` (схема не задана), `inputTokens`, `outputTokens`, `estimatedCost`, `model`, `provider`, `fallbackUsed`, `status`, `errorType`/`errorMessage`, `injectedContextReport` (`usedDocumentIds`, `usedVectorStoreIds`, `usedFileName`, `unresolved`, `tokens`). |
| Знання Xpert | `POST/PATCH/DELETE /api/v1/agents/{id}/vectorstores`, `POST/DELETE /api/v1/agents/{id}/attachments` | Прив'язка vector stores і документів до агента. |
| Knowledge Base | `buckets`, `buckets/{id}/objects` (файли), `documents` + `parts`, `imports/upload`, `vectorstores` (+ `documents`, `vectorize`, `search`) | Завантаження файлу (`imports/upload` з `createDocument`, `parsePartImage`, `parsePartTable`), перетворення об'єкта в документ, документи з частинами, vector stores, векторизація, семантичний пошук (`text`, `sourceId`). |
| Пакет | `GET /api/v1/grades/` | Пакет організації: `period`, `monthPrice`, `yearPrice`, ліміти `requests_to_agents` (градації з моделями, ціною за запит і за токени) і `vectorization_requests` (`unit`, `unitsLimit`, `pricePerUnit`). |
| Інше | `batches`, `ai-models/instruct`, `chats/messages`, `chats/instruct`, `system/*` | Пакетна обробка, прямий виклик моделі, старий чат-ендпоінт з параметрами LLM (`temperature`, `top_p`), службові. Для UI solveXplore основний ендпоінт `agents/{id}/messages`. |

## 2. Прогалини (що API не дає і що з цього випливає)

| # | Прогалина | Наслідок для solveXplore | Статус |
|---|---|---|---|
| G-1 | Немає стрімінгу відповіді (лише `application/json`, жодного `text/event-stream`). | Відповідь з'являється цілком. UX «як у Claude-чаті» без стрімінгу: індикатор «Xpert думає» з етапами. Стрімінг треба просити в платформи. | Питання до Michael (Q-21) |
| G-2 | API без стану: історія розмови передається в кожному запиті, збереження розмов в API немає. | solveXplore має власний бекенд і БД для розмов, назв, оцінок, спільних чатів. | Врахувано в BRD |
| G-3 | Автентифікація лише API-ключем організації; немає користувачів, ролей, запрошень. | Облікові записи, ролі, запрошення, сесії робить solveXplore. Кожна організація solveXplore зіставляється з API-ключем (і, можливо, `X-Tenant-Id`) платформи; ключ зберігається лише на сервері. | Питання до Michael (Q-22) |
| G-4 | `relevantSources` без схеми; є `injectedContextReport.usedDocumentIds`. | Блок «Джерела» можна побудувати щонайменше на рівні документів (`GET /documents/{id}`). Чи повертаються фрагменти тексту, з'ясувати в платформної команди. | Перевірити на тестовому тенанті |
| G-5 | Немає прав доступу до документів на рівні користувача. | Права на знання (V2) реалізує solveXplore: у кожному запиті передає лише ті `documentIds`/`vectorStoreIds`, до яких має доступ користувач. Потрібно перевірити, що явний список перекриває знання, прив'язані до агента. | Перевірити |
| G-6 | Шаблон Xpert віддає `systemPrompt`. | solveXplore ніколи не показує системний промпт клієнту; каталог і профіль Xpert беруть опис з власних метаданих. | Врахувано в BRD |
| G-7 | Немає метаданих Xpert для UI (аватар, приклади питань, обмеження, категорія). | solveXplore зберігає картку Xpert (вітрину) над `agents`/`templates`. | Врахувано в BRD |
| G-8 | Немає ендпоінту залишку споживання за період. | Лічильники рахує solveXplore з `inputTokens`/`outputTokens`/`estimatedCost` кожної відповіді і ліміти з `grades`. Або платформа додає ендпоінт usage. | Питання для V3 |
| G-9 | Немає статусу обробки файлу як окремого поля в описі (потрібна перевірка відповіді `imports/upload` і `vectorize`). | Статуси «в черзі / обробляється / готово / помилка» в Knowledge Base залежать від цього. | Перевірити для V2 |
| G-10 | Немає ендпоінтів для віджета й email. | Канали (V4) робить solveXplore поверх `agents/{id}/messages`. | Врахувано в BRD |
| G-11 | Список підтримуваних форматів файлів у специфікації не вказано. | Формати в BRD позначені [НЕМАЄ В ДЖЕРЕЛАХ] до підтвердження. | Перевірити |

## 3. Що треба для старту технічного документа V1
- Тестовий тенант і API-ключ (dev), щоб перевірити G-4, G-5, G-9 на реальних відповідях.
- Доступ до сторінок Confluence вище (або їх експорт у репозиторій).
- Контакт у платформній команді для питань щодо стрімінгу (G-1) і джерел (G-4).
