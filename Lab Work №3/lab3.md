# Лабораторная работа №3. Использование принципов проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| **Учащийся** | Мурзина Мария Александровна |
| **Группа** | РИС-23-3 |
| **Вариант** | Система автоматической верификации фактов политических выступлений |
| **Ссылка на работу №1** | [Лабораторная работа №1](https://github.com/Solace8595/political-video-fact-checker/tree/main/Lab%20Work%20№1) |
| **Ссылка на работу №2** | [Лабораторная работа №2](https://github.com/Solace8595/political-video-fact-checker/tree/main/Lab%20Work%20№2) |
| **Репозиторий** | [political-video-fact-checker](https://github.com/Solace8595/political-video-fact-checker) |
| **Выбранный вариант использования** | UC-01 [FR-01] — «Загрузка и анализ видеоматериала» |

**Тема:** Использование принципов проектирования на уровне методов и классов.

**Цель:** Получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

> **Статус реализации.** На момент подготовки отчёта программный продукт ещё не реализован. Поэтому диаграммы и код ниже описывают проектируемую реализацию UC-01. Приведённые фрагменты кода являются примерами проектируемых модулей, а не свидетельством уже работающего приложения. Перед сдачей практической части код необходимо перенести в проект, дополнить недостающими реализациями и проверить запуск.

## Краткое описание выбранного варианта использования

Для работы выбран вариант использования **UC-01 [FR-01] «Загрузка и анализ видеоматериала»**, описанный в лабораторной работе №1. Пользователь загружает видео с локального устройства или передаёт ссылку. Система проверяет входные данные, сохраняет исходный материал, запускает фоновую обработку, извлекает аудио, распознаёт речь, выделяет и классифицирует фактические утверждения, ищет сведения в разрешённых источниках и сопоставляет найденные материалы с утверждениями. По завершении система автоматически формирует отчёт, который пользователь может просмотреть или скачать.

Данный сценарий выбран потому, что он включает основную деловую логику системы и взаимодействие нескольких контейнеров и компонентов: Web UI, Backend API, Processing Worker, Redis, PostgreSQL, файлового хранилища и разрешённых внешних источников.

## Оглавление

1. [Диаграмма контейнеров](#1-диаграмма-контейнеров)
2. [Диаграмма компонентов](#2-диаграмма-компонентов)
3. [Диаграмма последовательности](#3-диаграмма-последовательности)
4. [Модель базы данных](#4-модель-базы-данных)
5. [Применение основных принципов разработки](#5-применение-основных-принципов-разработки)
6. [Дополнительные принципы разработки](#6-дополнительные-принципы-разработки)
7. [Заключение](#7-заключение)

---

## 1. Диаграмма контейнеров

В данном разделе представлена диаграмма контейнеров C4 из лабораторной работы №2. На ней показаны основные части системы, их взаимодействие, внешние информационные источники и используемые хранилища.

![Диаграмма контейнеров](../Lab%20Work%20%E2%84%962/с4/02-containers.png)

Для дальнейшей детализации выбран контейнер **Processing Worker**, поскольку в нём выполняется основная последовательность обработки видеоматериала: подготовка аудио, распознавание речи, выделение и классификация утверждений, поиск материалов, проверка фактов и формирование отчёта.

Диаграмма также показывает взаимодействие Backend API с Redis и файловым хранилищем, а Backend API и Processing Worker — с PostgreSQL. Разработчик управляет каталогом разрешённых источников через Web UI. Список разрешённых источников хранится в PostgreSQL, исходное видео, промежуточное аудио и временный отчёт размещаются в файловом хранилище.

---

## 2. Диаграмма компонентов

Для детализации выбран контейнер **Processing Worker**. Ниже представлена диаграмма его компонентов из лабораторной работы №2.

![Диаграмма компонентов Processing Worker](../Lab%20Work%20%E2%84%962/с4/04-components-worker.png)

Компоненты Processing Worker выполняют отдельные этапы обработки видеоматериала и проверки фактических утверждений.

| № | Компонент | Роль и назначение | Функциональное требование | Предполагаемый файл с кодом |
|---|---|---|---|---|
| 1 | `AnalysisTaskConsumer` | Получает задачу из Redis и координирует её выполнение | FR-03–FR-06, FR-12 | `src/worker/consumer.py` |
| 2 | `MediaProcessingService` | Проверяет и обрабатывает видео, извлекает аудио | FR-01, FR-02, FR-03 | `src/worker/services/media_processing.py` |
| 3 | `SpeechRecognitionService` | Преобразует аудио в текст | FR-04 | `src/worker/services/speech_recognition.py` |
| 4 | `ClaimExtractionService` | Выделяет фактические утверждения из транскрипции | FR-05 | `src/worker/services/claim_extraction.py` |
| 5 | `ClaimClassificationService` | Классифицирует выделенные утверждения | FR-06 | `src/worker/services/claim_classification.py` |
| 6 | `EvidenceSearchService` | Ищет материалы в разрешённых источниках | FR-07 | `src/worker/services/evidence_search.py` |
| 7 | `SourceRepository` | Получает каталог разрешённых источников из PostgreSQL | FR-08 | `src/worker/repositories/source_repository.py` |
| 8 | `VerificationService` | Сопоставляет утверждения с материалами и определяет статус проверки | FR-09, FR-10 | `src/worker/services/verification.py` |
| 9 | `ReportGenerationService` | Формирует итоговый отчёт | FR-12 | `src/worker/services/report_generation.py` |

Указанные пути являются предлагаемой структурой будущего программного кода. Выбранные компоненты используются далее в диаграмме последовательности и примерах проектирования. PostgreSQL предназначена для хранения каталога разрешённых источников. Промежуточные результаты передаются между компонентами в рамках текущей задачи, а видео, аудио и временный отчёт размещаются в файловом хранилище.

---

## 3. Диаграмма последовательности

Диаграмма последовательности описывает UC-01 [FR-01] «Загрузка и анализ видеоматериала». Она показывает взаимодействие пользователя, Web UI, компонентов Backend API и Processing Worker на протяжении всего процесса анализа видео.

В диаграмме приведены вызовы методов с параметрами и возвращаемые результаты. Альтернативные сценарии представлены конструкцией `alt`, необязательное получение содержимого найденных материалов — `opt`, а параллельная фоновая обработка и опрос состояния задачи — `par`.

**Исходный текст диаграммы:** `docs/sequence.mmd`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Пользователь
    participant UI as Web UI
    participant VC as VideoController
    participant App as AnalysisApplicationService
    participant Publisher as AnalysisTaskPublisher
    participant FS as File Storage
    participant Redis as Redis
    participant Consumer as AnalysisTaskConsumer
    participant Media as MediaProcessingService
    participant ASR as SpeechRecognitionService
    participant Extract as ClaimExtractionService
    participant Classify as ClaimClassificationService
    participant Search as EvidenceSearchService
    participant Repo as SourceRepository
    participant DB as PostgreSQL
    participant External as Разрешённые внешние источники
    participant Verify as VerificationService
    participant Report as ReportGenerationService
    participant RC as ReportController
    participant Reports as ReportsService

    User->>UI: selectVideo(file) / enterVideoUrl(url)
    UI->>VC: createAnalysis(file, videoUrl)
    VC->>App: createAnalysis(file, videoUrl)
    App->>App: validateInput(file, videoUrl)

    alt Видео некорректно или недоступно
        App-->>VC: ValidationError(code, message)
        VC-->>UI: 400 ValidationError(code, message)
        UI-->>User: showError(message)
    else Видео прошло проверку
        App->>App: createTaskId()
        App->>FS: saveVideo(file, videoUrl)
        FS-->>App: videoPath
        App->>Publisher: publishAnalysisTask(taskId, videoPath)
        Publisher->>Redis: enqueueTask(taskId, videoPath)
        Redis-->>Publisher: taskQueued(taskId)
        Publisher-->>App: taskPublished(taskId)
        App-->>VC: AnalysisAccepted(taskId)
        VC-->>UI: 202 AnalysisAccepted(taskId)
        UI-->>User: showProcessing(taskId)

        par Фоновая обработка видео
            Redis-->>Consumer: deliverTask(taskId, videoPath)
            Consumer->>Redis: setTaskStatus(taskId, processing)
            Redis-->>Consumer: statusUpdated

            Consumer->>Media: prepareAudio(videoPath)
            Media->>FS: readVideo(videoPath)
            FS-->>Media: videoFile
            Media->>Media: extractAudio(videoFile)
            Media->>FS: saveAudio(audioData)
            FS-->>Media: audioPath
            Media-->>Consumer: AudioPrepared(audioPath)

            Consumer->>ASR: transcribe(audioPath, language)

            alt Ошибка распознавания речи
                ASR-->>Consumer: RecognitionError(code, message)
                Consumer->>Redis: setTaskStatus(taskId, failed, message)
                Redis-->>Consumer: statusUpdated
            else Распознавание выполнено успешно
                ASR-->>Consumer: Transcript(text, segments)
                Consumer->>Extract: extractClaims(transcript)
                Extract-->>Consumer: claims
                Consumer->>Consumer: initializeAnalysisResult(claims)

                alt Фактические утверждения не найдены
                    Consumer->>Consumer: addWarning(claimsNotFound)
                else Утверждения найдены
                    Consumer->>Classify: classifyClaims(claims)
                    Classify-->>Consumer: classifiedClaims

                    Consumer->>Search: findEvidence(classifiedClaims)
                    Search->>Repo: getAllowedSources()
                    Repo->>DB: selectAllowedSources()
                    DB-->>Repo: sourceRecords
                    Repo-->>Search: allowedSources
                    Search->>External: searchClaims(classifiedClaims, allowedSources)

                    alt Внешний поисковый сервис недоступен
                        External-->>Search: SearchError(code, message)
                        Search-->>Consumer: EvidenceSearchResult(items, warning)
                    else Поиск выполнен успешно
                        External-->>Search: evidenceItems
                        Search-->>Consumer: EvidenceSearchResult(items, null)
                    end

                    opt Получено предупреждение о поиске
                        Consumer->>Consumer: addWarning(evidenceResult.warning)
                    end

                    Consumer->>Verify: verifyClaims(classifiedClaims, evidenceResult.items)
                    opt Требуется получение содержимого материалов
                        Verify->>External: fetchEvidenceContent(evidenceUrls)
                        External-->>Verify: sourceContent
                    end
                    Verify-->>Consumer: verificationResults
                    Consumer->>Consumer: updateAnalysisResult(verificationResults)
                end

                Consumer->>Report: generateReport(taskId, analysisResult, warnings)
                Report->>FS: saveTemporaryReport(taskId, reportContent)
                FS-->>Report: reportPath
                Report-->>Consumer: reportPath
                Consumer->>Redis: storeTaskResult(taskId, reportPath)
                Redis-->>Consumer: resultStored
                Consumer->>Redis: setTaskStatus(taskId, completed)
                Redis-->>Consumer: statusUpdated
            end

        and Опрос состояния задачи
            loop Пока задача находится в очереди или выполняется
                UI->>VC: getAnalysisStatus(taskId)
                VC->>App: getAnalysisStatus(taskId)
                App->>Redis: getTaskStatus(taskId)
                Redis-->>App: status
                App-->>VC: AnalysisStatus(status)
                VC-->>UI: AnalysisStatus(status)
            end
        end

        alt Анализ завершён успешно
            UI->>RC: getAnalysisReport(taskId)
            RC->>Reports: getReport(taskId)
            Reports->>Redis: getTaskResult(taskId)
            Redis-->>Reports: reportPath
            Reports->>FS: readReport(reportPath)
            FS-->>Reports: reportContent
            Reports-->>RC: Report(reportContent)
            RC-->>UI: AnalysisReport(reportContent)
            UI-->>User: displayReport(reportContent)
            User->>UI: downloadReport()
            UI-->>User: saveReportFile(reportContent)
        else Анализ завершился с ошибкой
            UI-->>User: showAnalysisError(status.error)
        end
    end
```

### 3.1. Пояснения к сценарию

1. Пользователь выбирает видеофайл или указывает ссылку на видеоматериал. Web UI передаёт данные в `VideoController` методом `createAnalysis(file, videoUrl)`. Контроллер вызывает `AnalysisApplicationService`, который проверяет входные данные.
2. Если видео некорректно или недоступно, система возвращает ошибку, а интерфейс отображает сообщение пользователю. В этом случае задача в очередь не отправляется.
3. Если проверка пройдена, `AnalysisApplicationService` сохраняет исходный материал в File Storage и передаёт задачу компоненту `AnalysisTaskPublisher`. Он помещает задачу в Redis. Backend API возвращает пользователю идентификатор задачи и сообщение о начале обработки.
4. `AnalysisTaskConsumer` получает задачу из Redis и передаёт видео компоненту `MediaProcessingService`. Этот компонент читает видео, извлекает аудиодорожку и сохраняет промежуточный аудиофайл в File Storage.
5. `SpeechRecognitionService` преобразует аудио в текст. Затем `ClaimExtractionService` выделяет фактические утверждения из транскрипции. Если распознавание завершается ошибкой, задача получает статус `failed`.
6. Если утверждения найдены, `ClaimClassificationService` определяет их типы. Далее `EvidenceSearchService` обращается к `SourceRepository`, который получает каталог разрешённых источников из PostgreSQL.
7. `EvidenceSearchService` выполняет поиск материалов во внешних источниках, используя полученный каталог. Если поисковый сервис недоступен, предупреждение передаётся в результат поиска, а проверка продолжается без найденных материалов.
8. `VerificationService` сопоставляет утверждения с найденными материалами и формирует результаты проверки. При необходимости компонент дополнительно получает содержимое найденных страниц из внешних источников. Если доказательств недостаточно, результат проверки должен отражать эту неопределённость.
9. Если фактические утверждения не найдены, классификация, поиск и проверка пропускаются. Система добавляет предупреждение и формирует отчёт с информацией об отсутствии утверждений.
10. `ReportGenerationService` формирует итоговый отчёт и сохраняет его во временном файловом хранилище. `AnalysisTaskConsumer` записывает путь к отчёту и статус задачи в Redis.
11. Пока задача находится в очереди или выполняется, Web UI периодически запрашивает её состояние через `VideoController` и `AnalysisApplicationService`. После успешного завершения интерфейс запрашивает отчёт через `ReportController` и `ReportsService`. Отчёт извлекается из File Storage, возвращается в Web UI и отображается пользователю. Пользователь может скачать отчёт.

### 3.2. Обработка альтернативных сценариев

- **Некорректное или недоступное видео.** Система возвращает ошибку проверки входных данных. Задача анализа не создаётся.
- **Ошибка распознавания речи.** Задача получает статус `failed`, а пользователь получает сообщение об ошибке.
- **Отсутствие фактических утверждений.** Проверка доказательств не выполняется, но система формирует отчёт с предупреждением об отсутствии утверждений.
- **Недоступность внешнего поискового сервиса.** Обработка продолжается без найденных материалов. В результат проверки и отчёт передаётся информация о том, что поиск не выполнен и доказательств недостаточно.

### 3.3. Используемые хранилища

- **Redis** — очередь фоновых задач, состояние выполнения и путь к сформированному отчёту.
- **PostgreSQL** — каталог разрешённых информационных источников.
- **File Storage** — исходные видеофайлы, промежуточные аудиофайлы и временные отчёты.

Результаты анализа хранятся временно и не предполагают ведения постоянной истории проверок.

---

## 4. Модель базы данных

В данном разделе отдельно рассмотрены фактическая структура PostgreSQL, предусмотренная архитектурой лабораторной работы №2, и дополнительная логическая ER-модель, подготовленная для выполнения требования лабораторной работы №3 о наличии не менее пяти сущностей.

### 4.1. Фактическая структура PostgreSQL

В архитектуре системы предусмотрена база данных PostgreSQL с одной таблицей `INFORMATION_SOURCE`. Она предназначена для хранения каталога разрешённых информационных источников, используемых при поиске доказательств.

Разработчик управляет каталогом через Web UI. Backend API обрабатывает действия по управлению источниками, а сведения сохраняются в PostgreSQL. Processing Worker также обращается к базе данных для получения списка разрешённых источников во время анализа видео.

Структура таблицы `INFORMATION_SOURCE`:

| Поле | Тип данных | Ограничения |
|---|---|---|
| `id` | `INTEGER` | PK, NOT NULL |
| `name` | `VARCHAR(255)` | NOT NULL |
| `url` | `TEXT` | NOT NULL, UNIQUE |
| `country` | `VARCHAR(100)` | NOT NULL |
| `language` | `VARCHAR(50)` | NOT NULL |
| `reliability_score` | `NUMERIC(3,2)` | NOT NULL |

Таблица `INFORMATION_SOURCE` предназначена только для хранения сведений об информационных источниках. Транскрипции, выделенные утверждения, доказательства и отчёты в PostgreSQL не сохраняются.

### 4.2. Дополнительная логическая ER-модель

Для выполнения требования лабораторной работы №3 разработана дополнительная логическая ER-модель, включающая пять сущностей: `VIDEO`, `ANALYSIS`, `CLAIM`, `INFORMATION_SOURCE` и `EVIDENCE`.

Эта модель описывает возможное расширение системы, при котором появится возможность сохранять сведения о видеоматериалах, запусках анализа, выделенных утверждениях и найденных доказательствах. Она не является текущей физической схемой PostgreSQL.

**Исходный текст диаграммы:** `docs/erd.mmd`.

```mermaid
erDiagram
    VIDEO ||--o{ ANALYSIS : has
    ANALYSIS ||--o{ CLAIM : contains
    CLAIM ||--o{ EVIDENCE : supported_by
    INFORMATION_SOURCE ||--o{ EVIDENCE : publishes

    VIDEO {
        BIGINT id PK "NOT NULL"
        VARCHAR original_name "VARCHAR(255), NOT NULL"
        TEXT source_url UK "NULL; UNIQUE для непустых значений"
        VARCHAR media_format "VARCHAR(50), NOT NULL"
        TIMESTAMP uploaded_at "NOT NULL"
    }

    ANALYSIS {
        BIGINT id PK "NOT NULL"
        BIGINT video_id FK "NOT NULL"
        VARCHAR status "VARCHAR(30), NOT NULL"
        TIMESTAMP started_at "NOT NULL"
        TIMESTAMP completed_at "NULL"
    }

    CLAIM {
        BIGINT id PK "NOT NULL"
        BIGINT analysis_id FK "NOT NULL"
        TEXT claim_text "NOT NULL"
        VARCHAR claim_type "VARCHAR(50), NOT NULL"
        VARCHAR verification_status "VARCHAR(50), NOT NULL"
    }

    INFORMATION_SOURCE {
        INTEGER id PK "NOT NULL"
        VARCHAR name "VARCHAR(255), NOT NULL"
        TEXT url UK "NOT NULL"
        VARCHAR country "VARCHAR(100), NOT NULL"
        VARCHAR language "VARCHAR(50), NOT NULL"
        NUMERIC reliability_score "NUMERIC(3,2), NOT NULL"
    }

    EVIDENCE {
        BIGINT id PK "NOT NULL"
        BIGINT claim_id FK "NOT NULL"
        INTEGER source_id FK "NOT NULL"
        TEXT evidence_url "NOT NULL"
        TEXT excerpt "NULL"
        VARCHAR evidence_polarity "VARCHAR(30), NOT NULL"
    }
```

### 4.3. Описание сущностей

| Сущность | Назначение |
|---|---|
| `VIDEO` | Хранит сведения об исходном видеоматериале: название файла, ссылку, формат и дату загрузки. |
| `ANALYSIS` | Хранит сведения о запуске анализа видео, его состоянии и времени выполнения. |
| `CLAIM` | Хранит фактические утверждения, выделенные из транскрипции, их типы и статусы проверки. |
| `INFORMATION_SOURCE` | Хранит каталог разрешённых информационных источников и оценки их надёжности. |
| `EVIDENCE` | Хранит найденные материалы, связанные с проверяемыми утверждениями и информационными источниками. |

### 4.4. Связи между сущностями

- `VIDEO 1 — 0..* ANALYSIS`: одному видеоматериалу может соответствовать ноль или несколько запусков анализа. Каждый запуск анализа относится к одному видеоматериалу.
- `ANALYSIS 1 — 0..* CLAIM`: один запуск анализа может содержать ноль или несколько утверждений. Каждое утверждение относится к одному запуску анализа.
- `CLAIM 1 — 0..* EVIDENCE`: одному утверждению может соответствовать ноль или несколько найденных материалов. Каждый материал связан с одним утверждением.
- `INFORMATION_SOURCE 1 — 0..* EVIDENCE`: один информационный источник может предоставить ноль или несколько материалов. Каждый материал связан с одним источником.

Таким образом, между сущностями `CLAIM` и `INFORMATION_SOURCE` формируется связь многие-ко-многим, реализованная через промежуточную сущность `EVIDENCE`.

В модели предусмотрены первичные ключи `PK`, обеспечивающие уникальную идентификацию записей, и внешние ключи `FK`, связывающие записи разных сущностей. Обязательные поля обозначены ограничением `NOT NULL`, уникальные — `UNIQUE`.

Поле `source_url` сущности `VIDEO` допускает значение `NULL`, поскольку видеоматериал может быть загружен непосредственно с устройства пользователя, без указания ссылки. Ограничение уникальности применяется к непустым значениям. В PostgreSQL стандартное ограничение `UNIQUE` допускает несколько значений `NULL`.

### 4.5. Обоснование выбранной модели

Фактическая структура PostgreSQL ограничена одной таблицей `INFORMATION_SOURCE` и соответствует архитектуре лабораторной работы №2. Дополнительная логическая ER-модель из пяти сущностей демонстрирует возможное расширение системы при появлении требования сохранять историю анализов, выделенные утверждения и найденные доказательства. Остальные сущности этой модели имеют проектный характер и не входят в текущую физическую схему PostgreSQL.

---

## 5. Применение основных принципов разработки

В данном разделе рассмотрено применение принципов KISS, YAGNI, DRY и SOLID. Примеры на TypeScript относятся к проектируемой клиентской части Web UI, разрабатываемой с использованием React. Сквозной пример взаимодействия Backend API и Processing Worker приведён отдельно в подразделе 5.9.

### 5.1. KISS — «делай проще»

**Где:** `web/src/utils/formatAnalysisStatus.ts`.

Принцип KISS предполагает использование простых и понятных решений без излишнего усложнения кода. В системе он применяется при преобразовании технического статуса анализа в текст, отображаемый пользователю.

```typescript
export type AnalysisStatus =
  | "queued"
  | "processing"
  | "completed"
  | "failed";

export function formatAnalysisStatus(
  status: AnalysisStatus
): string {
  switch (status) {
    case "queued":
      return "Ожидает обработки";
    case "processing":
      return "Выполняется анализ";
    case "completed":
      return "Анализ завершён";
    case "failed":
      return "Ошибка анализа";
    default: {
      const exhaustiveCheck: never = status;
      return exhaustiveCheck;
    }
  }
}
```

**Что даёт:** функция выполняет одну понятную операцию — преобразует статус задачи в текст. Простая реализация облегчает чтение и дальнейшее изменение кода.

### 5.2. YAGNI — «не понадобится — не делай»

**Где:** `web/src/pages/AnalysisPage.tsx`.

Принцип YAGNI предполагает отказ от реализации функций, которые не предусмотрены текущими требованиями проекта. В текущей версии системы не предусмотрены личные кабинеты и история предыдущих проверок. Поэтому интерфейс отображает состояние текущей задачи, не создавая дополнительные механизмы хранения истории анализов.

```tsx
import { useState } from "react";

export function AnalysisPage() {
  const [taskId, setTaskId] = useState<string | null>(null);

  return (
    <main>
      <h1>Проверка видеоматериала</h1>
      {taskId ? (
        <p>Идентификатор задачи: {taskId}</p>
      ) : (
        <p>Выберите видео для анализа</p>
      )}
      <button onClick={() => setTaskId("example-task-id")}>
        Показать состояние текущей задачи
      </button>
    </main>
  );
}
```

**Что даёт:** интерфейс содержит только необходимые для текущего сценария элементы. Не создаются дополнительные страницы истории проверок, профили пользователей и механизмы архивирования результатов, которые не входят в требования первой версии системы.

### 5.3. DRY — «не повторяйся»

**Где:** `web/src/api/request.ts`.

Принцип DRY предполагает, что повторяющаяся логика должна быть вынесена в отдельную функцию или модуль. В системе он применяется при выполнении HTTP-запросов к Backend API.

```typescript
export async function apiRequest<T>(
  url: string,
  options?: RequestInit
): Promise<T> {
  const response = await fetch(url, options);

  if (!response.ok) {
    throw new Error(`Ошибка запроса: ${response.status}`);
  }

  return response.json() as Promise<T>;
}
```

Пример повторного использования общей функции:

```typescript
import { apiRequest } from "./request";

interface AnalysisStatusResponse {
  status: string;
}

interface AnalysisReportResponse {
  report: string;
}

export function getAnalysisStatus(taskId: string) {
  return apiRequest<AnalysisStatusResponse>(
    `/api/analysis/${taskId}/status`
  );
}

export function getAnalysisReport(taskId: string) {
  return apiRequest<AnalysisReportResponse>(
    `/api/analysis/${taskId}/report`
  );
}
```

**Что даёт:** общая логика отправки запросов и обработки ошибок находится в одном месте. При необходимости изменить способ взаимодействия с Backend API достаточно обновить одну функцию, а не исправлять каждый запрос отдельно.

### 5.4. SRP — принцип единственной ответственности

**Где:** `web/src/components/VideoUploadForm.tsx` и `web/src/components/AnalysisReport.tsx`.

Принцип SRP предполагает, что каждый класс или компонент должен иметь одну основную обязанность. В интерфейсе загрузка видеоматериала и отображение итогового отчёта выполняются разными компонентами.

```tsx
// VideoUploadForm.tsx

interface VideoUploadFormProps {
  onFileSelected: (file: File) => void;
}

export function VideoUploadForm({
  onFileSelected,
}: VideoUploadFormProps) {
  function handleChange(
    event: React.ChangeEvent<HTMLInputElement>
  ) {
    const file = event.target.files?.[0];

    if (file) {
      onFileSelected(file);
    }
  }

  return (
    <section>
      <h2>Загрузка видео</h2>
      <input
        type="file"
        accept="video/*"
        onChange={handleChange}
      />
    </section>
  );
}
```

```tsx
// AnalysisReport.tsx

interface AnalysisReportProps {
  report: string;
}

export function AnalysisReport({
  report,
}: AnalysisReportProps) {
  return (
    <section>
      <h2>Результаты проверки</h2>
      <pre>{report}</pre>
    </section>
  );
}
```

**Что даёт:** каждый компонент отвечает за отдельную часть интерфейса. Изменение способа загрузки видео не требует изменения компонента отображения отчёта. Это упрощает разработку, тестирование и сопровождение Web UI.

### 5.5. OCP — принцип открытости/закрытости

**Где:** `web/src/utils/analysisStatusLabels.ts`.

Принцип OCP предполагает, что программные компоненты должны допускать расширение функциональности без необходимости изменять уже существующую логику. Для отображения статусов анализа используется отдельный объект соответствий.

```typescript
import type { AnalysisStatus } from "./formatAnalysisStatus";

export const analysisStatusLabels: Record<AnalysisStatus, string> = {
  queued: "Ожидает обработки",
  processing: "Выполняется анализ",
  completed: "Анализ завершён",
  failed: "Ошибка анализа",
};

export function getStatusLabel(
  status: AnalysisStatus
): string {
  return analysisStatusLabels[status];
}
```

**Что даёт:** представление статусов отделено от компонентов интерфейса. При расширении набора статусов необходимо дополнить тип и таблицу соответствий, но компонентам, которые используют `getStatusLabel()`, не требуется менять свою логику.

### 5.6. LSP — принцип подстановки Барбары Лисков

**Где:** `web/src/services/reportFormatters.ts`.

Принцип LSP предполагает, что реализации одного интерфейса должны быть взаимозаменяемыми без нарушения ожидаемого поведения программы. В системе можно предусмотреть разные способы подготовки содержимого отчёта.

```typescript
export interface ReportFormatter {
  format(title: string, content: string): string;
}

export class MarkdownReportFormatter implements ReportFormatter {
  format(title: string, content: string): string {
    return `# ${title}\n\n${content}`;
  }
}

export class PlainTextReportFormatter implements ReportFormatter {
  format(title: string, content: string): string {
    return `${title}\n\n${content}`;
  }
}

export function prepareReport(
  formatter: ReportFormatter,
  title: string,
  content: string
): string {
  return formatter.format(title, content);
}
```

**Что даёт:** обе реализации соблюдают общий контракт `ReportFormatter`: принимают заголовок и содержимое отчёта и возвращают строку. Поэтому вызывающий код может использовать любой форматтер, не меняя собственную логику.

### 5.7. ISP — принцип разделения интерфейсов

**Где:** `web/src/api/interfaces/analysisApi.ts`.

Принцип ISP предполагает, что компоненты не должны зависеть от методов, которые им не нужны. В системе операции загрузки видеоматериала, получения статуса и получения отчёта представлены отдельными интерфейсами.

```typescript
export interface VideoUploadApi {
  createAnalysis(file: File): Promise<string>;
}

export interface AnalysisStatusApi {
  getStatus(taskId: string): Promise<string>;
}

export interface AnalysisReportApi {
  getReport(taskId: string): Promise<string>;
}
```

Компонент загрузки видео использует только интерфейс загрузки:

```typescript
import type { VideoUploadApi } from "../api/interfaces/analysisApi";

export class VideoUploadService {
  constructor(private readonly api: VideoUploadApi) {}

  async upload(file: File): Promise<string> {
    return this.api.createAnalysis(file);
  }
}
```

**Что даёт:** каждый компонент получает только те операции, которые необходимы для его работы. Это уменьшает связанность компонентов и упрощает изменение отдельных частей API.

### 5.8. DIP — принцип инверсии зависимостей

**Где:** `web/src/services/analysisService.ts`.

Принцип DIP предполагает, что основная логика приложения должна зависеть от абстракций, а не от конкретных реализаций. В системе сервис анализа работает через интерфейс `AnalysisApi`, а не обращается непосредственно к HTTP-запросам.

```typescript
export interface AnalysisApi {
  createAnalysis(file: File): Promise<string>;
  getStatus(taskId: string): Promise<string>;
}

export class AnalysisService {
  constructor(private readonly api: AnalysisApi) {}

  async startAnalysis(file: File): Promise<string> {
    return this.api.createAnalysis(file);
  }

  async getStatus(taskId: string): Promise<string> {
    return this.api.getStatus(taskId);
  }
}
```

Конкретная реализация взаимодействия с Backend API:

```typescript
import { apiRequest } from "../api/request";
import type { AnalysisApi } from "./analysisService";

interface CreateAnalysisResponse {
  taskId: string;
}

interface StatusResponse {
  status: string;
}

export class HttpAnalysisApi implements AnalysisApi {
  async createAnalysis(file: File): Promise<string> {
    const formData = new FormData();
    formData.append("file", file);

    const result = await apiRequest<CreateAnalysisResponse>(
      "/api/analysis",
      {
        method: "POST",
        body: formData,
      }
    );

    return result.taskId;
  }

  async getStatus(taskId: string): Promise<string> {
    const result = await apiRequest<StatusResponse>(
      `/api/analysis/${taskId}/status`
    );

    return result.status;
  }
}
```

**Что даёт:** `AnalysisService` не зависит от конкретного способа отправки HTTP-запросов. При необходимости реализацию `HttpAnalysisApi` можно заменить тестовой или другой реализацией, не изменяя основную логику работы с анализом видео.

### 5.9. Сквозной пример взаимодействия слоёв

Для демонстрации сквозного среза рассмотрим взаимодействие Backend API и Processing Worker при выполнении UC-01 [FR-01]. Пример показывает вариант загрузки локального видеофайла. Передача ссылки на видео также предусмотрена сценарием UC-01 и должна обрабатываться отдельной ветвью входной валидации и сохранения исходного материала.

На стороне Backend API компонент `AnalysisApplicationService` сохраняет видео через файловое хранилище и передаёт задачу компоненту `AnalysisTaskPublisher`.

```python
from pathlib import Path
from typing import BinaryIO, Protocol
from uuid import uuid4


class VideoStorage(Protocol):
    def save_video(self, uploaded_file: BinaryIO) -> Path:
        ...


class AnalysisTaskPublisher(Protocol):
    def publish(self, task_id: str, video_path: Path) -> None:
        ...


class AnalysisApplicationService:
    def __init__(
        self,
        video_storage: VideoStorage,
        task_publisher: AnalysisTaskPublisher,
    ):
        self._video_storage = video_storage
        self._task_publisher = task_publisher

    def create_analysis(self, uploaded_file: BinaryIO) -> str:
        task_id = uuid4().hex
        video_path = self._video_storage.save_video(uploaded_file)
        self._task_publisher.publish(task_id, video_path)
        return task_id
```

После передачи задачи в Redis её получает `AnalysisTaskConsumer` в Processing Worker. Он запускает конвейер анализа.

```python
from dataclasses import dataclass
from pathlib import Path


@dataclass
class AnalysisTask:
    task_id: str
    video_path: Path


class AnalysisPipeline:
    def __init__(
        self,
        media_service,
        speech_service,
        extraction_service,
        classification_service,
        search_service,
        verification_service,
        report_service,
        report_storage,
    ):
        self.media_service = media_service
        self.speech_service = speech_service
        self.extraction_service = extraction_service
        self.classification_service = classification_service
        self.search_service = search_service
        self.verification_service = verification_service
        self.report_service = report_service
        self.report_storage = report_storage

    def run(self, task: AnalysisTask) -> Path:
        audio_path = self.media_service.prepare_audio(task.video_path)
        transcript = self.speech_service.transcribe(audio_path)
        claims = self.extraction_service.extract(transcript)

        warnings = []
        verification_results = []

        if not claims:
            warnings.append("Фактические утверждения не найдены")
        else:
            classified_claims = self.classification_service.classify(claims)
            evidence = self.search_service.find_evidence(classified_claims)
            verification_results = self.verification_service.verify(
                classified_claims,
                evidence,
            )

        report_content = self.report_service.generate(
            task.task_id,
            claims,
            verification_results,
            warnings,
        )

        return self.report_storage.save_report(
            task.task_id,
            report_content,
        )
```

Обработка задачи и обновление её состояния:

```python
class AnalysisTaskConsumer:
    def __init__(self, pipeline, task_status_store):
        self.pipeline = pipeline
        self.task_status_store = task_status_store

    def handle(self, task: AnalysisTask) -> None:
        self.task_status_store.set_status(task.task_id, "processing")

        try:
            report_path = self.pipeline.run(task)
        except Exception as error:
            self.task_status_store.set_failed(
                task.task_id,
                str(error),
            )
            raise

        self.task_status_store.set_completed(
            task.task_id,
            str(report_path),
        )
```

В данном примере `AnalysisApplicationService` относится к прикладному слою Backend API и отвечает за создание задачи анализа. `AnalysisTaskPublisher` передаёт задачу в очередь Redis. В Processing Worker компонент `AnalysisTaskConsumer` получает задачу и запускает `AnalysisPipeline`, который последовательно вызывает специализированные сервисы обработки видео, распознавания речи, выделения и классификации утверждений, поиска доказательств, проверки и формирования отчёта.

Путь к сформированному отчёту сохраняется во временном файловом хранилище, а состояние задачи и путь к результату передаются в Redis. Приведённые фрагменты демонстрируют проектируемую структуру взаимодействия компонентов. Для полноценного запуска необходимо реализовать конкретные адаптеры файлового хранилища, Redis/Celery, PostgreSQL, FFmpeg, faster-whisper и внешнего поискового сервиса.

### 5.10. Сводная таблица принципов проектирования

| Принцип | Где применяется | Фрагмент кода / модуль | Что даёт |
|---|---|---|---|
| KISS | Отображение статуса анализа | `formatAnalysisStatus.ts` | Простое преобразование технического статуса в понятный пользователю текст |
| YAGNI | Экран текущего анализа | `AnalysisPage.tsx` | Отказ от не предусмотренных требованийми личного кабинета и истории проверок |
| DRY | HTTP-запросы | `api/request.ts`, `apiRequest()` | Единая обработка запросов и ошибок |
| SRP | Компоненты загрузки и отчёта | `VideoUploadForm.tsx`, `AnalysisReport.tsx` | Разделение обязанностей компонентов интерфейса |
| OCP | Представление статусов | `analysisStatusLabels.ts` | Расширение набора представлений статусов без изменения компонентов-потребителей |
| LSP | Форматирование отчётов | `reportFormatters.ts`, `ReportFormatter` | Взаимозаменяемость реализаций общего контракта |
| ISP | Интерфейсы API | `analysisApi.ts` | Зависимость компонентов только от необходимых операций |
| DIP | Сервис анализа | `analysisService.ts`, `AnalysisApi` | Независимость основной логики от конкретной HTTP-реализации |

---

## 6. Дополнительные принципы разработки

### 6.1. BDUF — масштабное проектирование прежде всего

**Что это:** BDUF (Big Design Up Front) — подход, при котором основная часть архитектуры и деталей системы проектируется до начала реализации. Он предполагает предварительное определение компонентов, структуры данных, взаимодействий и технических решений.

**Применимость в проекте:** До начала программной реализации определены функциональные требования, контейнеры, компоненты и основной сценарий взаимодействия. Это необходимо, поскольку обработка видео включает несколько последовательно связанных этапов и внешние интеграции. При этом детальное проектирование всех возможных функций заранее нецелесообразно.

**Заключение: частично применяем.** Предварительно проектируем основные компоненты и контракты, но не пытаемся детально спроектировать каждую техническую особенность до проверки моделей распознавания и поиска. Это снижает риск избыточного проектирования.

### 6.2. SoC — разделение ответственности

**Что это:** SoC (Separation of Concerns) — принцип разделения системы на части, каждая из которых отвечает за отдельную область функциональности. Он позволяет уменьшить взаимозависимость компонентов и упростить их разработку и сопровождение.

**Применимость в проекте:** Web UI отвечает за взаимодействие с пользователем; Backend API — за приём запросов, проверку входных данных и управление задачами; Processing Worker — за обработку видео и проверку утверждений. `SourceRepository` отвечает за получение каталога разрешённых источников из PostgreSQL, а файловое хранилище — за размещение исходного видео, промежуточного аудио и временного отчёта.

**Заключение: применяем.** Разделение ответственности отражено в контейнерной и компонентной архитектуре, уменьшает связанность частей системы и упрощает их тестирование и изменение.

### 6.3. MVP — минимально жизнеспособный продукт

**Что это:** MVP (Minimum Viable Product) — минимальная версия продукта, содержащая основные функции, необходимые для решения главной задачи пользователя. Она позволяет проверить работоспособность решения до расширения функциональности.

**Применимость в проекте:** Первая версия должна поддерживать основной сценарий UC-01: загрузку видео или передачу ссылки, извлечение аудио, распознавание речи, выделение и классификацию утверждений, поиск по ограниченному каталогу источников, формирование результатов проверки и отчёта.

**Заключение: применяем.** В первую версию не включаются личные кабинеты, история анализов и постоянное хранение отчётов, поскольку эти функции не требуются для проверки основной идеи системы.

### 6.4. PoC — доказательство концепции

**Что это:** PoC (Proof of Concept) — предварительная проверка технической или концептуальной осуществимости решения. Она помогает выяснить, могут ли выбранные технологии и подходы обеспечить достижение поставленной цели.

**Применимость в проекте:** До разработки полного приложения целесообразно провести эксперимент: взять тестовое видео, получить транскрипцию, выделить несколько утверждений, выполнить поиск по разрешённым источникам и сформировать пробный отчёт. Для этого не требуется сразу разрабатывать весь пользовательский интерфейс и инфраструктуру.

**Заключение: применяем как предварительный этап.** PoC позволит проверить техническую реализуемость ключевой цепочки и оценить качество распознавания речи, извлечения утверждений и поиска доказательств до разработки полноценной версии системы.

---

## 7. Заключение

В работе выбран вариант использования UC-01 [FR-01] «Загрузка и анализ видеоматериала» из лабораторной работы №1. Для детализации использованы контейнер Processing Worker и его компоненты из C4-модели лабораторной работы №2. Диаграмма последовательности показывает путь запроса от пользователя через Web UI и Backend API до фоновой обработки, обращения к файловому хранилищу и PostgreSQL, поиска внешних материалов и возврата отчёта.

В модели данных отдельно представлены фактическая структура PostgreSQL, содержащая каталог разрешённых источников, и дополнительная логическая ER-модель из пяти сущностей, предназначенная для демонстрации возможного расширения системы. Эти модели не смешиваются: дополнительные сущности не объявляются частью текущей физической схемы базы данных.

На примерах проектируемого кода рассмотрены принципы KISS, YAGNI, DRY и SOLID. Для проекта также обоснованы решения по применению BDUF, SoC, MVP и PoC. Приведённые фрагменты кода описывают предполагаемую реализацию и должны быть перенесены в проект, дополнены и проверены перед тем, как работа будет представлена как реализованная.
