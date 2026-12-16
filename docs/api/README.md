# Xplore API: що бере solveXplore

Джерело: [`xplore-api.json`](xplore-api.json), OpenAPI 3.0.0, «Consolidated API» v1.4.5, сервер `https://api.xplore.it.com`. Отримано від Michael 16.12.2026 разом з посиланнями на Confluence: «Xplore API Integration» (SCOLLAB/444531307) і «Documentation Space» (SCOLLAB/427232662). Сторінки Confluence ще не прочитані (немає доступу з цієї машини), Також використано PDF «Xplore API 1.4.5 – Developer Reference: Per-Request Context Injection» (Softengi, грудень 2026), отриманий від Michael 16.12.2026; короткий конспект у розділі 4. Решта ендпоінтів описана в «Xplore API 1.4.2 Developer Reference» (у нас його немає).

**Рішення (Michael, 16.12.2026):** solveXplore це інтерфейс до Xplore API. Логіка Xperts виконується на Xplore Platform.

## 1. Карта API на сутності solveXplore

| Сутність solveXplore | API | Що є в специфікації |
|---|---|---|
| Організація | `POST /api/auth/token` (api_key → Bearer access/refresh token), заголовок `X-Tenant-Id` (необов'язковий) | Автентифікація на рівні API-ключа організації. Користувачів, ролей, запрошень в API немає. |
| Xpert | `GET/POST/PATCH/DELETE /api/v1/agents`, `GET /api/v1/agents/templates` | Агент створюється з шаблону: `name`, `templateID`, `temperatureID`, `specInstruction`, `redundancy`. Список агентів: `id`, `name`, `description`, вартість токенів. Шаблон: `name`, `description`, `systemPrompt`, `maxInputTokens`, `maxOutputTokens`, `usePrevMessages`. Аватара, прикладів питань, категорії немає. |
| Повідомлення Xpert | `POST /api/v1/agents/{id}/messages` | Вхід: масив `messages` (`role`, `content`, `attachments`: `base64`, `bucket`) і, з 1.4.5, необов'язковий контекст запиту на верхньому рівні: `documentIds` (до 10), `vectorStoreIds` (до 3), `similarityThreshold`, `inlineFile` (1 файл до 25 МБ). Див. розділ 4. Вихід (JSON, один раз): `answer`, `relevantSources` (схема не задана), `inputTokens`, `outputTokens`, `estimatedCost`, `model`, `provider`, `fallbackUsed`, `status`, `errorType`/`errorMessage`, `injectedContextReport` (`usedDocumentIds`, `usedVectorStoreIds`, `usedFileName`, `unresolved`, `tokens`; лише коли в запиті був контекст). |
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
| G-4 | `relevantSources` без схеми. `injectedContextReport` описує лише контекст, переданий у запиті, а не постійні знання Xpert. | Джерела з постійних знань Xpert показуємо з `relevantSources` (формат і наявність фрагментів з'ясувати); для документів, переданих у запиті, беремо `usedDocumentIds`, а `unresolved` показуємо як «документ недоступний». | Перевірити на тестовому тенанті |
| G-5 | Немає прав доступу до документів на рівні користувача. За 1.4.5 контекст запиту **додається** до постійних знань Xpert і ніколи їх не заміняє. | Обмежити знання переліком у запиті неможливо. Тому постійні знання Xpert = лише те, що можна бачити всім в організації; знання з обмеженим доступом передаються в запиті тільки для тих, кому вони дозволені. Ліміти: до 3 vector stores і 10 документів на запит, тобто «простір знань з обмеженим доступом» = окремий vector store. | Обмеження для V2, питання Q-24 |
| G-6 | Шаблон Xpert віддає `systemPrompt`. | solveXplore ніколи не показує системний промпт клієнту; каталог і профіль Xpert беруть опис з власних метаданих. | Врахувано в BRD |
| G-7 | Немає метаданих Xpert для UI (аватар, приклади питань, обмеження, категорія). | solveXplore зберігає картку Xpert (вітрину) над `agents`/`templates`. | Врахувано в BRD |
| G-8 | Немає ендпоінту залишку споживання за період. | Лічильники рахує solveXplore з `inputTokens`/`outputTokens`/`estimatedCost` кожної відповіді і ліміти з `grades`. Або платформа додає ендпоінт usage. | Питання для V3 |
| G-9 | Немає статусу обробки файлу як окремого поля в описі (потрібна перевірка відповіді `imports/upload` і `vectorize`). | Статуси «в черзі / обробляється / готово / помилка» в Knowledge Base залежать від цього. | Перевірити для V2 |
| G-10 | Немає ендпоінтів для віджета й email. | Канали (V4) робить solveXplore поверх `agents/{id}/messages`. | Врахувано в BRD |
| G-11 | Список підтримуваних форматів файлів у специфікації не вказано. | Формати в BRD позначені [НЕМАЄ В ДЖЕРЕЛАХ] до підтвердження. | Перевірити |
| G-12 | Вкладення в чаті: 1 файл до 25 МБ на запит; API без стану, тож файл треба надсилати знову з кожним наступним запитом, де він потрібен. Зображення й PDF мають бути в `supportedMimeTypes` моделі (`GET /api/v1/agents/{id}` → grades). | solveXplore зберігає вкладення розмови і повторно передає його в наступних запитах (або перетворює на тимчасовий документ і передає через `documentIds`). Кілька файлів в одному повідомленні: лише через тимчасові документи (до 10). | Врахувано в BRD (FR-CHAT-11) |
| G-13 | Документи в `documentIds` передаються повним текстом; `inputTokens` включає вставлений контекст. | Режим «питання саме по цьому документу» дорогий для довгих документів: це впливає на облік (Q-10) і на ліміт контексту (обрізається платформою). | Врахувати в моделі вартості V3 |

## 3. Що треба для старту технічного документа V1
- Тестовий тенант і API-ключ (dev), щоб перевірити G-4, G-9, G-12 на реальних відповідях.
- Доступ до сторінок Confluence вище (або їх експорт у репозиторій).
- Контакт у платформній команді для питань щодо стрімінгу (G-1) і джерел (G-4).

## 4. Конспект 1.4.5: контекст запиту (Per-Request Context Injection)

Джерело: PDF «Xplore API 1.4.5 – Developer Reference», грудень 2026. У `xplore-api.json` ці поля вже є і збігаються з PDF.

**Що нового.** До одного запиту можна додати документи, vector stores і один inline-файл поверх постійної конфігурації Xpert. Платформа використовує їх лише для цього запиту: нічого не зберігає, конфігурацію Xpert не змінює, у наступних запитах не застосовує. Усі поля необов'язкові; без них поведінка як раніше.

**Ендпоінти:** `POST /api/v1/agents/{id}/messages`, `POST /api/v1/ai-models/instruct`, `POST /api/v1/batches/bulk` (контекст на кожен елемент), `POST /api/v1/batches/instruct`.

| Поле | Ліміт | Поведінка |
|---|---|---|
| `documentIds` | до 10 | `id` з `GET /api/v1/documents/` (не `objectId`). У контекст іде **повний текст** документа; дублікати рахуються в ліміт. |
| `vectorStoreIds` | до 3 | `id` з `GET /api/v1/vectorstores/`. Шукається за останнім повідомленням користувача **додатково** до vector stores Xpert; store, уже прив'язаний до Xpert, шукається один раз з порогом Xpert. |
| `similarityThreshold` | 0.0–1.0 | Лише для vector stores із запиту. |
| `inlineFile` | 1 файл, 25 МБ після декодування | `{ fileName, contentType, content(base64) }`. Текст іде як текст, зображення/PDF як вкладення моделі (мають бути в `supportedMimeTypes`). |

**Помилки.** Перевищення будь-якого ліміту, поріг поза 0–1 або неповний `inlineFile` → `400 { error: "BadRequest", message }`, нічого не обробляється. Невідомі або чужі посилання запит **не зупиняють**: вони пропускаються й повертаються в `injectedContextReport.unresolved` з причиною `not_found` або `content_unavailable`.

**Відповідь.** `injectedContextReport` (лише коли був контекст): `usedDocumentIds`, `usedVectorStoreIds`, `usedFileName`, `unresolved[]`. `inputTokens` враховує вставлений контекст.

**Поведінка.** Контекст поєднується з постійними знаннями Xpert і ніколи їх не заміняє. Якщо контекст більший за вікно моделі, платформа його обрізає. `/agents/{id}/messages` без стану: контекст треба передавати знову в кожному запиті, де він потрібен. У batch кожен елемент ізольований.

**Автентифікація (уточнення).** `POST /api/auth/refresh` з `refresh_token`, при недійсному токені 403.

### Що це дає solveXplore
- **Файл у чаті (FR-CHAT-11)** підтримується напряму через `inlineFile`. Це дешевше, ніж очікувалось, тому пропонуємо перенести «один файл у повідомленні» у V1 (Q-23).
- **«Питання по цьому документу»** (UC-09, документ поруч із чатом): передаємо `documentIds`, і модель бачить документ повністю, а не уривки пошуку.
- **Права на знання (V2)** будуються на моделі «постійні знання Xpert = спільні, обмежені простори = vector stores у запиті» (G-5, Q-24).
- **Знання каналу (V4, FR-KNOW-10)**: контекст лише розширює знання, тому для віджета чи email потрібен окремий агент із власним набором постійних знань.
- **Batch з контекстом** можна використати для V5 (задачі за розкладом, пакетна обробка документів).
