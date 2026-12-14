# 3. Дизайн системы SupplyLink (версия 0.1)

> Документ описывает, *как* будут реализованы требования из [`02-requirements.md`](02-requirements.md). Пометка **[Допущение]** — наше решение, которое нужно подтвердить командой или руководителем. Диаграммы в формате Mermaid отображаются прямо на GitHub.

## 3.1. Выбор стека

| Слой | Выбор | Альтернатива | Обоснование |
|------|-------|--------------|-------------|
| Фронтенд | **React + TypeScript**, Vite, библиотека графиков Recharts, i18n (react-i18next) | — | Указано в презентации; большая экосистема, поддержка KZ/RU через i18n |
| Бэкенд API | **Python 3.12 + FastAPI** **[Допущение]** | Java + Spring Boot | Один язык с ML (pandas, scikit-learn, XGBoost) → нет отдельного сервиса-переводчика, меньше кода для команды из 4 человек; автоматическая документация OpenAPI. Java оправдана, если DE-участник сильнее в Java |
| Фоновые задачи | Celery (или RQ) + Redis | APScheduler | Ночной пересчёт прогнозов, загрузка погоды, обработка импорта не блокируют API |
| БД | **PostgreSQL 16** | — | Указано в презентации; транзакции, Row-Level Security для изоляции тенантов, JSONB для параметров моделей |
| ML | pandas, scikit-learn, **XGBoost / LightGBM**, statsmodels | Prophet | См. раздел 3.6 |
| Погода | **Open-Meteo API** (архив + прогноз на 16 дней, без ключа) **[Допущение]** | OpenWeatherMap, Visual Crossing | Бесплатный архив погоды для обучения и прогноз для предсказания; для коммерческого использования нужен платный тариф |
| Праздники РК | Собственная таблица `holiday` + первоначальное заполнение из официального списка (Закон РК «О праздниках в РК») | Библиотека `holidays` (Python) | Переносы выходных объявляются постановлением правительства ежегодно — нужна возможность ручной правки |
| Инфраструктура | Docker, docker compose, Nginx (TLS), GitHub Actions (CI) | Kubernetes | Достаточно для MVP и пилота |
| Хранилище файлов | Локальный том / S3-совместимое (MinIO) | — | Исходные файлы импорта хранятся 30 дней для разбора ошибок |

## 3.2. Архитектура (контейнерная диаграмма)

```mermaid
flowchart LR
    U["Пользователь<br/>(браузер, ПК/смартфон)"] -->|HTTPS| NG["Nginx<br/>TLS, статика, rate limit"]
    NG --> FE["React SPA<br/>KZ/RU"]
    NG -->|/api| API["FastAPI<br/>REST API, RBAC, валидация"]
    API --> DB[("PostgreSQL<br/>данные бизнесов, RLS")]
    API --> R[("Redis<br/>очередь задач, кеш")]
    API --> FS[("Файлы импорта<br/>MinIO / том")]
    R --> W["Celery Workers"]
    W --> IMP["Import Service<br/>разбор CSV/XLSX"]
    W --> EXT["External Data Worker<br/>погода, праздники"]
    W --> ML["ML Service<br/>обучение и прогноз"]
    W --> ORD["Order Engine<br/>расчёт заказа"]
    W --> NOT["Notification Service<br/>e-mail, в приложении"]
    IMP --> DB
    EXT -->|HTTPS| WAPI["Open-Meteo API"]
    EXT --> DB
    ML --> DB
    ML --> MR[("Реестр моделей<br/>файлы + model_run")]
    ORD --> DB
    NOT -->|SMTP| MAIL["Почтовый сервис"]
```

**Принцип:** модульный монолит. Один репозиторий и один кодовый проект бэкенда, разделённый на модули (`auth`, `catalog`, `imports`, `external`, `forecasting`, `orders`, `notifications`, `analytics`). API и воркеры — один и тот же код, запущенный в разных контейнерах. Это проще микросервисов для команды из 4 человек и позволяет позже выделить ML в отдельный сервис.

### Компоненты

| Компонент | Ответственность | Требования |
|-----------|-----------------|-----------|
| React SPA | Экраны, графики, i18n, формы | FR-25, NFR-05/06 |
| FastAPI | REST API, аутентификация (JWT), RBAC, валидация (Pydantic), аудит | FR-01–FR-08, SEC-01–SEC-10 |
| Import Service | Проверка файла, сопоставление колонок, нормализация, upsert продаж | FR-09–FR-14, SEC-07 |
| External Data Worker | Ежедневно в 03:00 (Asia/Almaty) загружает погоду по городам точек; ведёт календарь праздников | FR-15–FR-16 |
| ML Service | Формирует признаки, обучает модель (раз в неделю), строит прогноз (каждую ночь), считает метрики | FR-18–FR-20, FR-26, NFR-01, NFR-09 |
| Order Engine | Считает рекомендованный заказ и риски нехватки/списания | FR-21–FR-23, FR-27 |
| Notification Service | Создаёт уведомления, отправляет e-mail | FR-27 |

## 3.3. Основные потоки

### Поток «Импорт → прогноз → заказ»

```mermaid
sequenceDiagram
    actor M as Менеджер
    participant FE as React
    participant API as FastAPI
    participant Q as Redis/Celery
    participant IMP as Import Service
    participant ML as ML Service
    participant ORD as Order Engine
    participant DB as PostgreSQL

    M->>FE: Загружает sales.xlsx
    FE->>API: POST /imports (файл)
    API->>API: Проверка роли, размера, типа файла
    API->>DB: import_job (status=uploaded)
    API->>Q: задача parse_import
    API-->>FE: 202 Accepted, job_id
    Q->>IMP: parse_import
    IMP->>DB: предпросмотр + ошибки (status=preview)
    M->>FE: Подтверждает сопоставление колонок
    FE->>API: POST /imports/{id}/confirm
    API->>Q: задача apply_import
    Q->>IMP: apply_import
    IMP->>DB: upsert sale, stock_snapshot (status=done)
    IMP->>Q: задача forecast(location)
    Q->>ML: forecast(location)
    ML->>DB: читает продажи, погоду, праздники
    ML->>DB: пишет forecast
    ML->>Q: задача recommend(location)
    Q->>ORD: recommend(location)
    ORD->>DB: order_recommendation, notification
    FE->>API: GET /orders/recommendations
    API-->>FE: список «сколько заказать»
```

### Ночной цикл (Asia/Almaty)

| Время | Задача |
|-------|--------|
| 03:00 | Загрузка фактической погоды за вчера и прогноза на 16 дней |
| 03:30 | Обновление признаков (feature store в таблицах) |
| 04:00 | Прогноз по всем точкам; по воскресеньям — переобучение модели |
| 05:00 | Расчёт рекомендаций, рисков, уведомлений |
| 05:30 | Расчёт метрик точности за прошедший день |

## 3.4. Схема базы данных

```mermaid
erDiagram
    BUSINESS ||--o{ APP_USER : "имеет"
    BUSINESS ||--o{ LOCATION : "имеет"
    BUSINESS ||--o{ PRODUCT : "имеет"
    BUSINESS ||--o{ SUPPLIER : "имеет"
    APP_USER ||--o{ USER_LOCATION : "доступ"
    LOCATION ||--o{ USER_LOCATION : "доступ"
    SUPPLIER ||--o{ PRODUCT : "поставляет"
    LOCATION ||--o{ SALE : ""
    PRODUCT ||--o{ SALE : ""
    LOCATION ||--o{ STOCK_SNAPSHOT : ""
    PRODUCT ||--o{ STOCK_SNAPSHOT : ""
    LOCATION ||--o{ IMPORT_JOB : ""
    APP_USER ||--o{ IMPORT_JOB : "загрузил"
    CITY ||--o{ LOCATION : ""
    CITY ||--o{ WEATHER_DAILY : ""
    MODEL_RUN ||--o{ FORECAST : "создал"
    LOCATION ||--o{ FORECAST : ""
    PRODUCT ||--o{ FORECAST : ""
    PURCHASE_ORDER ||--o{ ORDER_LINE : ""
    SUPPLIER ||--o{ PURCHASE_ORDER : ""
    LOCATION ||--o{ PURCHASE_ORDER : ""
    PRODUCT ||--o{ ORDER_LINE : ""
    BUSINESS ||--o{ NOTIFICATION : ""
    BUSINESS ||--o{ AUDIT_LOG : ""

    BUSINESS {
        uuid id PK
        text name
        text default_language "kk / ru"
        timestamptz created_at
    }
    APP_USER {
        uuid id PK
        uuid business_id FK
        citext email UK
        text password_hash "Argon2id"
        text role "owner/manager/viewer"
        text totp_secret_enc
        bool is_active
    }
    USER_LOCATION {
        uuid user_id FK
        uuid location_id FK
    }
    CITY {
        int id PK
        text name
        numeric lat
        numeric lon
    }
    LOCATION {
        uuid id PK
        uuid business_id FK
        int city_id FK
        text name
        text type "cafe / shop"
    }
    SUPPLIER {
        uuid id PK
        uuid business_id FK
        text name
        int lead_time_days
        text delivery_weekdays "например 1,4"
    }
    PRODUCT {
        uuid id PK
        uuid business_id FK
        uuid supplier_id FK
        text sku
        text name
        text category
        text unit "шт, кг, л"
        int shelf_life_days
        numeric pack_size
        numeric min_order_qty
        numeric purchase_price_kzt
        bool is_active
    }
    SALE {
        bigint id PK
        uuid business_id FK
        uuid location_id FK
        uuid product_id FK
        date sale_date
        numeric quantity
        numeric revenue_kzt
        bool stockout_flag
        uuid import_job_id FK
    }
    STOCK_SNAPSHOT {
        bigint id PK
        uuid business_id FK
        uuid location_id FK
        uuid product_id FK
        date snapshot_date
        numeric on_hand
        numeric in_transit
        numeric written_off
    }
    IMPORT_JOB {
        uuid id PK
        uuid business_id FK
        uuid location_id FK
        uuid user_id FK
        text file_name
        text status "uploaded/preview/done/failed"
        jsonb column_mapping
        int rows_ok
        int rows_failed
        jsonb errors
    }
    WEATHER_DAILY {
        int city_id FK
        date day
        bool is_forecast
        numeric temp_max
        numeric temp_min
        numeric precipitation_mm
        int weather_code
    }
    HOLIDAY {
        date day PK
        text name_kk
        text name_ru
        text kind "holiday/day_off/transfer_workday"
    }
    MODEL_RUN {
        uuid id PK
        uuid business_id FK
        text algorithm
        jsonb params
        numeric wape
        numeric mae
        numeric baseline_wape
        text artifact_path
        bool is_active
        timestamptz trained_at
    }
    FORECAST {
        uuid model_run_id FK
        uuid location_id FK
        uuid product_id FK
        date target_date
        numeric yhat
        numeric yhat_lower
        numeric yhat_upper
        text reliability "high/low"
    }
    PURCHASE_ORDER {
        uuid id PK
        uuid business_id FK
        uuid location_id FK
        uuid supplier_id FK
        date delivery_date
        text status "draft/confirmed/sent"
        uuid created_by FK
    }
    ORDER_LINE {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        numeric recommended_qty
        numeric final_qty
        jsonb explanation
    }
    NOTIFICATION {
        uuid id PK
        uuid business_id FK
        uuid location_id FK
        uuid product_id FK
        text kind "shortage/waste"
        text message
        bool is_read
    }
    AUDIT_LOG {
        bigint id PK
        uuid business_id FK
        uuid user_id FK
        text action
        text entity
        jsonb details
        inet ip
        timestamptz created_at
    }
```

**Ключевые решения по БД:**
- Уникальность `SALE (location_id, product_id, sale_date)` → повторный импорт делает upsert, а не дубликат (US-03).
- Все таблицы с данными клиента содержат `business_id`; включён Row-Level Security: `USING (business_id = current_setting('app.business_id')::uuid)` (SEC-04).
- `WEATHER_DAILY` и `HOLIDAY` — общие справочники без `business_id` (погода по городу одинакова для всех).
- `ORDER_LINE` хранит и `recommended_qty`, и `final_qty` — так мы измеряем, насколько пользователи доверяют рекомендации (FR-22).
- Индексы: `SALE (business_id, location_id, product_id, sale_date)`, `FORECAST (location_id, product_id, target_date)`.
- `SALE` можно партиционировать по году, когда данных станет много (не нужно для MVP).

## 3.5. Макеты основных экранов (wireframes)

Навигация (левое меню): **Панель · Прогноз · Заказы · Товары · Импорт · Уведомления · Настройки**. В шапке: выбор точки, переключатель KZ/RU, профиль.

### Экран 1. Панель (Dashboard)
```
┌───────────────────────────────────────────────────────────────────────┐
│ SupplyLink   [Точка: Кофейня на Абая ▾]          [KZ|RU]  Айгерим ▾   │
├────────────┬──────────────────────────────────────────────────────────┤
│ ▸ Панель   │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│   Прогноз  │  │Выручка 7д│ │Точность  │ │Риск      │ │Риск      │     │
│   Заказы   │  │1 240 000₸│ │WAPE 18%  │ │нехватки 5│ │списания 3│     │
│   Товары   │  │ +6% к пр.│ │наивн. 27%│ │ товаров  │ │ 14 500 ₸ │     │
│   Импорт   │  └──────────┘ └──────────┘ └──────────┘ └──────────┘     │
│   Уведомл.3│  Продажи: факт и прогноз, 14 дней                         │
│   Настройки│  ▁▃▅▇▅▃▂ ┆ ▃▅▆█▆▄ (пунктир — прогноз)  ☀ 28° 🎉 Наурыз  │
│            │  ┌ Нужно заказать сегодня ───────────────┐ ┌ Риски ─────┐ │
│            │  │ Молоко 3,2%   100 л  Поставщик A  [→] │ │ ⚠ Сливки   │ │
│            │  │ Круассаны      60 шт Поставщик B  [→] │ │ ⏳ Салат    │ │
│            │  └───────────────────────────────────────┘ └────────────┘ │
└────────────┴──────────────────────────────────────────────────────────┘
```

### Экран 2. Прогноз по товару
```
┌─ Прогноз ──────────────────────────────────────────────────────────────┐
│ Товар: [Молоко 3,2% ▾]   Горизонт: (7) (14) (30) дней   Надёжность: ●  │
│                                                                        │
│   л │        факт ───   прогноз - - -   интервал ░░░                   │
│ 40 ─┤            ▃      ░░▆░░                                          │
│ 20 ─┤ ▂▃▅▃▂▃▅▃▂▃▅▃▂▃▅  ▃▅▆▅▃▅▆                                         │
│     └──────────────────┬──────────────── дни                           │
│                       сегодня   🎉 22.03 Наурыз   ☀ 31°               │
│ Почему такой прогноз:                                                  │
│  • Выходные: +18%   • Жара (>28°): +9%   • Праздник: +25%              │
│ Таблица по дням: дата | прогноз | мин–макс | погода | праздник        │
└────────────────────────────────────────────────────────────────────────┘
```

### Экран 3. Рекомендация заказа
```
┌─ Заказы › Новый заказ ─────────────────────────────────────────────────┐
│ Поставщик: [Молочная ферма ▾]  Поставка: 16.12.2026  Следующая: 19.12  │
│ ┌────────────┬────────┬──────┬────────┬────────┬───────────┬────────┐ │
│ │Товар       │Прогноз │Страх.│Остаток │В пути  │Рекоменд.  │Заказ   │ │
│ │            │до след.│запас │        │        │(кратн.)   │        │ │
│ ├────────────┼────────┼──────┼────────┼────────┼───────────┼────────┤ │
│ │Молоко 3,2% │ 120 л  │ 15 л │  35 л  │   0    │  100 л    │[100]   │ │
│ │Сливки 10%  │  18 л  │  3 л │  25 л  │   0    │    0      │[  0] ⏳│ │
│ │Сыр творож. │  9 кг  │  2 кг│   4 кг │   0    │    7 кг   │[  8]✎  │ │
│ └────────────┴────────┴──────┴────────┴────────┴───────────┴────────┘ │
│ Итого: 412 300 ₸     [Сохранить черновик] [Подтвердить] [PDF] [Excel] │
└────────────────────────────────────────────────────────────────────────┘
```
✎ — количество изменено пользователем; ⏳ — риск списания по сроку годности.

### Экран 4. Импорт данных (мастер из 3 шагов)
```
┌─ Импорт продаж ────────────────────────────────────────────────────────┐
│ ① Файл  ──  ② Колонки  ──  ③ Проверка                                  │
│                                                                        │
│ ② Сопоставьте колонки   Шаблон: [UMAG ▾]                               │
│   «Дата продажи»   →  [Дата ▾]                                         │
│   «Наименование»   →  [Товар ▾]                                        │
│   «Кол-во»         →  [Количество ▾]                                   │
│   «Сумма»          →  [Выручка ▾]                                      │
│ ③ Готово к загрузке: 9 812 строк ✓   Ошибок: 14 ✗ [Показать]           │
│   стр. 145: дата «31.02.2026» некорректна                              │
│   стр. 610: товар «Латте XL» не найден → [Создать] [Пропустить]        │
│                                [Назад]  [Импортировать корректные]     │
└────────────────────────────────────────────────────────────────────────┘
```

### Экран 5. Товары и Экран 6. Настройки
- **Товары:** таблица с поиском и фильтром по категории; карточка товара: единица, срок годности, кратность, минимальный заказ, цена, поставщик; график продаж.
- **Настройки:** точки и город; поставщики и дни поставки; пользователи и роли; уровень сервиса (страховой запас: 90 / 95 / 98%); язык; 2FA; журнал действий; удаление аккаунта.

> Прототип в Figma по этим wireframe делает DMD (задача T-14 в [`04-tasks.md`](04-tasks.md)).

## 3.6. Выбор ML-модели

### Постановка задачи
Прогноз дневного спроса `y(точка, товар, дата)` на горизонт 1–30 дней. Данные: обычно 6–24 месяцев истории, сотни–тысячи товаров, много нулей у редких товаров, сильная недельная сезонность.

### Признаки
| Группа | Признаки |
|--------|----------|
| Календарь | день недели, день месяца, месяц, неделя года, выходной |
| Праздники РК | праздник, предпраздничный день, послепраздничный день, дней до ближайшего праздника, перенос рабочего дня |
| Погода | температура max/min, осадки, отклонение температуры от нормы месяца |
| История (лаги) | продажи t-7, t-14, t-28; скользящие средние 7/28 дней; среднее по тому же дню недели за 4 недели |
| Товар | категория, цена, срок годности (как категориальные/числовые) |
| Наличие | флаг дефицита (дни с stockout исключаются или помечаются) |

### Кандидаты

| Модель | Плюсы | Минусы | Роль |
|--------|-------|--------|------|
| **Сезонный наивный** (тот же день прошлой недели) | Простой, честный ориентир | Не учитывает погоду и праздники | **Baseline** — модель обязана его обыграть |
| Среднее по дню недели за 4 недели | Устойчив к шуму | То же | Резервный метод для коротких рядов (FR-20) |
| SARIMA / ETS (statsmodels) | Классика рядов, интерпретируемость | Одна модель на ряд → тысячи моделей; внешние факторы учитываются плохо | Сравнение в главе диплома |
| Prophet | Праздники «из коробки» | Медленный на тысячах рядов; часто слабее бустинга на дневных данных | Опционально |
| Random Forest | Устойчив, мало настроек | Не экстраполирует, тяжелее по памяти | Кандидат |
| **XGBoost / LightGBM (глобальная модель)** | Одна модель на все товары точки/бизнеса, легко добавлять погоду и праздники, быстрый, хорошо работает на табличных данных, есть SHAP-объяснения | Нужна аккуратная работа с лагами для многодневного горизонта | **Основной кандидат** |

### Решение
**Основная модель — глобальный градиентный бустинг (XGBoost; LightGBM как альтернатива) с функцией потерь Tweedie** (подходит для неотрицательных продаж с нулями). **[Допущение: подтвердить экспериментом]**
- Одна модель на бизнес (или на категорию при большом числе товаров): товары «учатся» друг у друга, что важно при короткой истории малого бизнеса.
- Многодневный горизонт: прямая стратегия — используем только лаги ≥ 7 дней (для горизонта 7 дней) и ≥ 28 дней для горизонта 30, либо отдельные модели по корзинам горизонта (1–7, 8–14, 15–30).
- Интервалы прогноза: квантильная регрессия (квантили 0,1 и 0,9) или эмпирические ошибки backtest — используются для страхового запаса.
- Объяснение (FR-24): SHAP-значения, агрегированные в группы «день недели / погода / праздник / тренд».
- Финальный выбор делается по результатам сравнения RF, XGBoost, SARIMA и baseline на одних и тех же данных — это и есть экспериментальная часть диплома.

### Оценка качества
- **Backtest со скользящим окном (rolling origin):** 4 окна по 7 дней в конце истории; обучение только на данных до начала окна.
- **WAPE** = Σ|факт − прогноз| / Σ факт — основная метрика (устойчива к нулям, понятна бизнесу в %).
- **MAE** — по каждому товару в единицах (л, шт).
- **Критерий приёмки модели:** WAPE ниже сезонного наивного минимум на 10% (NFR-01); модель не хуже baseline ни в одной из основных категорий.
- Бизнес-метрики (для главы об эффекте): доля дней с дефицитом, объём списаний в ₸ при симуляции заказов по прогнозу vs по факту.

### Данные для экспериментов **[Допущение]**
1. Реальные выгрузки от 1–3 пилотных точек (после интервью, с соглашением о конфиденциальности).
2. Пока их нет — открытые наборы (например, датасеты продаж кофейни/пекарни с Kaggle) + исторические погода Open-Meteo по Алматы, чтобы отладить конвейер.

## 3.7. Алгоритм рекомендации заказа

```
период покрытия P = дни до следующей поставки после этой + lead time
спрос D = Σ прогноз(t) за P
страховой запас SS = z × σ_ошибки × √P        (z = 1,65 для уровня сервиса 95%)
нетто = D + SS − остаток − в пути
нетто = min(нетто, прогноз за срок годности − остаток)   # не заказываем больше, чем успеем продать
заказ = 0, если нетто ≤ 0; иначе max(мин. заказ, ⌈нетто / кратность⌉ × кратность)
```
Пример из презентации: D = 120 л, SS = 15 л, остаток 35 л → заказ 100 л.

## 3.8. API (основные эндпоинты)

| Метод и путь | Назначение | Роли |
|--------------|-----------|------|
| `POST /auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` | Аутентификация | все |
| `GET/POST/PATCH /locations`, `/products`, `/suppliers` | Справочники | owner (запись), manager (чтение/частично) |
| `POST /imports`, `GET /imports/{id}`, `POST /imports/{id}/confirm` | Импорт | owner, manager |
| `GET /forecasts?location&product&horizon` | Прогноз | все |
| `GET /orders/recommendations?location&supplier` | Рекомендация | owner, manager |
| `POST /orders`, `PATCH /orders/{id}`, `GET /orders/{id}/export?format=pdf|xlsx` | Заказы | owner, manager |
| `GET /analytics/accuracy`, `/analytics/effect` | Аналитика | все |
| `GET /notifications`, `PATCH /notifications/{id}` | Уведомления | все |
| `GET /audit-log` | Журнал | owner |

## 3.9. Дизайн безопасности (модель угроз STRIDE, кратко)

| Угроза | Пример для SupplyLink | Мера (требование) |
|--------|----------------------|-------------------|
| **S**poofing — подмена личности | Подбор пароля владельца | Argon2id, блокировка, rate limit, 2FA (SEC-01, SEC-10, FR-04) |
| **T**ampering — изменение данных | Подмена количества в заказе через API | Проверка прав на сервере, аудит (SEC-03, SEC-09) |
| **R**epudiation — отказ от действий | «Я не менял заказ» | Неизменяемый журнал аудита (SEC-09) |
| **I**nformation disclosure — утечка | Бизнес А видит продажи бизнеса Б (IDOR) | `business_id` + RLS, тесты межтенантного доступа (SEC-04) |
| **D**enial of service | Загрузка файла 1 ГБ или «zip-бомбы» xlsx | Лимит 10 МБ, лимит строк, обработка в воркере с таймаутом (SEC-07) |
| **E**levation of privilege | Менеджер назначает себе роль owner | Смена ролей только owner, проверка на сервере (SEC-03) |

Границы доверия: браузер ↔ Nginx (TLS) ↔ API ↔ БД (внутренняя сеть Docker, БД не публикуется наружу) ↔ внешний Weather API (только исходящие запросы, ответы валидируются).

## 3.10. Развёртывание

```mermaid
flowchart TB
    subgraph VPS["Облачный сервер (VPS в РК) [Допущение]"]
        NGX[nginx:443] --> FEc[frontend]
        NGX --> APIc[api]
        APIc --> PG[(postgres)]
        APIc --> RD[(redis)]
        WK[worker] --> PG
        WK --> RD
        BT[beat — планировщик] --> RD
        BK[backup — ежедневный pg_dump, зашифрованный] --> PG
    end
    GH[GitHub Actions: тесты, линтеры, сканирование] -->|образ| VPS
```

Окружения: `dev` (локально, docker compose), `staging` (для демонстрации и security-тестов), `prod` (пилот).

## 3.11. Праздничные дни РК для календаря (2026–2027)

1–2 января (Новый год), 7 января (Рождество, православное), 8 марта, 21–23 марта (Наурыз), 1 мая, 7 мая (День защитника Отечества), 9 мая, 6 июля (День столицы), 30 августа (День Конституции), 25 октября (День Республики), 16 декабря (День Независимости), Курбан айт (дата меняется ежегодно). Плюс переносы выходных по постановлению правительства на каждый год.

> **[Допущение]** Список нужно сверить с актуальной редакцией Закона РК «О праздниках в Республике Казахстан» и постановлением о переносах на 2027 год (задача T-18 в [`04-tasks.md`](04-tasks.md)).
