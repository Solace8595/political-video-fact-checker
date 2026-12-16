# Лабораторная работа №3. Использование принципов проектирования на уровне методов и классов

## Титульный блок

| Поле | Значение |
|---|---|
| Учащийся | Мурзина Мария Александровна |
| Группа | РИС-23-3 |
| Вариант | Система автоматической верификации фактов политических выступлений |
| Ссылка на работу №1 | https://github.com/Solace8595/political-video-fact-checker/tree/main/Lab%20Work%20№1 |
| Ссылка на работу №2 | https://github.com/Solace8595/political-video-fact-checker/tree/main/Lab%20Work%20№2 |
| Репозиторий | https://github.com/Solace8595/political-video-fact-checker |
| Выбранный вариант использования | UC-01 [FR-01] — «Загрузка и анализ видеоматериала» |

**Тема:** Использование принципов проектирования на уровне методов и классов.

**Цель:** Получить опыт проектирования и реализации модулей с использованием принципов KISS, YAGNI, DRY, SOLID и других.

> **Статус реализации.** На момент подготовки отчёта программный продукт ещё не реализован. Поэтому диаграммы и код ниже описывают проектируемую реализацию UC-01. Приведённые фрагменты кода являются основой для будущих файлов проекта, а не свидетельством уже работающего приложения. Перед сдачей практической части их необходимо перенести в проект, дополнить недостающими реализациями и проверить запуск.

## Краткое описание выбранного варианта использования

Для работы выбран вариант использования **UC-01 [FR-01] «Загрузка и анализ видеоматериала»**, уже описанный в лабораторной работе №1. Пользователь загружает видео с локального устройства или передаёт ссылку. Система проверяет входные данные, сохраняет исходный материал, запускает фоновую обработку, извлекает аудио, распознаёт речь, выделяет и классифицирует фактические утверждения, ищет сведения в разрешённых источниках и сопоставляет найденные материалы с утверждениями. По завершении система автоматически формирует отчёт, который пользователь может просмотреть или скачать.

Основной поток соответствует UC-01 из ЛР1. Альтернативные сценарии включают некорректный или недоступный видеоматериал, ошибку распознавания речи, отсутствие фактических утверждений и недостаточность доказательств.

## Оглавление

1. Диаграммы модели C4
2. Диаграмма последовательности
3. Модель базы данных (ERD)
4. Реализация сквозного сценария и применение KISS, YAGNI, DRY, SOLID
5. Дополнительные принципы: BDUF, SoC, MVP, PoC
6. Заключение

---

## 1. Диаграммы модели C4

В данном разделе представлены диаграммы контейнеров и компонентов C4 из лабораторной работы №2. Для дальнейшей программной реализации выбран контейнер `Processing Worker`, в котором выполняется основная логика обработки видеоматериалов и проверки фактических утверждений.

### 1.1. Диаграмма контейнеров

![Диаграмма контейнеров](../Lab%20Work%20%E2%84%962/с4/02-containers.png)

На диаграмме представлены основные контейнеры системы, их взаимодействие и используемые хранилища.

Для дальнейшей детализации выбран **Processing Worker**, поскольку он отвечает за обработку видео, распознавание речи, выделение и классификацию утверждений, поиск информации, проверку фактов и формирование итогового отчёта.

### 1.2. Диаграмма компонентов

![Диаграмма компонентов Processing Worker](../Lab%20Work%20%E2%84%962/с4/04-components-worker.png)

На диаграмме показана внутренняя структура контейнера `Processing Worker`. Его компоненты выполняют отдельные этапы обработки видеоматериала.

| № | Компонент | Назначение | Связанные требования |
|---|---|---|---|
| 1 | `AnalysisTaskConsumer` | Получение задач из Redis и управление процессом обработки | FR-03–FR-06 |
| 2 | `MediaProcessingService` | Проверка и обработка видео, извлечение аудио | FR-01, FR-02, FR-03 |
| 3 | `SpeechRecognitionService` | Преобразование речи в текст | FR-04 |
| 4 | `ClaimExtractionService` | Выделение фактических утверждений из текста | FR-05 |
| 5 | `ClaimClassificationService` | Классификация выделенных утверждений | FR-06 |
| 6 | `EvidenceSearchService` | Поиск материалов в разрешённых источниках | FR-07 |
| 7 | `SourceRepository` | Получение каталога разрешённых источников из PostgreSQL | FR-08 |
| 8 | `VerificationService` | Сопоставление утверждений с найденными материалами и определение статуса проверки | FR-09, FR-10 |
| 9 | `ReportGenerationService` | Формирование итогового отчёта | FR-12 |

Выбранные компоненты будут использоваться при проектировании диаграммы последовательности и рассмотрении принципов KISS, YAGNI, DRY и SOLID в последующих разделах работы.

PostgreSQL используется для хранения каталога разрешённых источников. Промежуточные результаты обработки передаются между компонентами в рамках текущей задачи, а видео, аудио и временный отчёт размещаются в файловом хранилище.

---

## 2. Диаграмма последовательности

Диаграмма последовательности описывает UC-01 [FR-01] «Загрузка и анализ видеоматериала». Она показывает взаимодействие пользователя, Web UI, Backend API и компонентов Processing Worker на протяжении всего процесса анализа видео.

Для построения диаграммы использованы компоненты, представленные в C4-модели. Вызовы между компонентами обозначены именами методов и передаваемыми параметрами. Возвращаемые значения показаны обратными стрелками. Для отображения альтернативных сценариев и параллельных процессов используются конструкции `alt`, `opt` и `par`.
## 2. Диаграмма последовательности

Диаграмма последовательности описывает UC-01 [FR-01] «Загрузка и анализ видеоматериала». Она показывает взаимодействие пользователя, Web UI, Backend API и компонентов Processing Worker на протяжении всего процесса анализа видео.

Для построения диаграммы использованы компоненты, представленные в C4-модели. Вызовы между компонентами обозначены именами методов и передаваемыми параметрами. Возвращаемые значения показаны обратными стрелками. Для отображения альтернативных сценариев и параллельных процессов используются конструкции `alt`, `opt` и `par`.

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
    participant External as Внешние источники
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
        VC-->>UI: 400 ValidationError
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
            Consumer->>Redis: reserveTask(queueName)
            Redis-->>Consumer: AnalysisTask(taskId, videoPath)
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
            alt Ошибка распознавания
                ASR-->>Consumer: RecognitionError(code, message)
                Consumer->>Redis: setTaskStatus(taskId, failed)
                Redis-->>Consumer: statusUpdated
            else Распознавание успешно
                ASR-->>Consumer: Transcript(text, segments)
                Consumer->>Extract: extractClaims(transcript)
                Extract-->>Consumer: claims

                alt Утверждения не найдены
                    Note over Consumer,Extract: Фактические утверждения отсутствуют
                    Consumer->>Consumer: createEmptyAnalysisResult()
                else Утверждения найдены
                    Consumer->>Classify: classifyClaims(claims)
                    Classify-->>Consumer: classifiedClaims

                    Consumer->>Search: findEvidence(classifiedClaims)
                    Search->>Repo: getAllowedSources()
                    Repo->>DB: selectAllowedSources()
                    DB-->>Repo: sourceRecords
                    Repo-->>Search: allowedSources

                    Search->>External: searchClaims(classifiedClaims, allowedSources)
                    alt Поисковый сервис недоступен
                        External-->>Search: SearchError(code, message)
                        Search->>Search: buildResultWithoutEvidence()
                    else Поиск выполнен успешно
                        External-->>Search: evidenceItems
                        Search->>Search: buildEvidenceResult(evidenceItems)
                    end

                    Search-->>Consumer: evidenceResult
                    Consumer->>Verify: verifyClaims(classifiedClaims, evidenceResult)

                    opt Требуется получение содержимого материалов
                        Verify->>External: fetchEvidenceContent(evidenceUrls)
                        External-->>Verify: sourceContent
                    end

                    Verify-->>Consumer: verificationResults
                    Consumer->>Consumer: buildAnalysisResult(verificationResults)
                end

                Consumer->>Report: generateReport(taskId, analysisResult)
                Report->>FS: saveTemporaryReport(taskId, reportContent)
                FS-->>Report: reportPath
                Report-->>Consumer: reportPath
                Consumer->>Redis: storeTaskResult(taskId, reportPath)
                Redis-->>Consumer: resultStored
                Consumer->>Redis: setTaskStatus(taskId, completed)
                Redis-->>Consumer: statusUpdated
            end

        and Проверка состояния задачи
            loop Пока задача выполняется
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
            UI->>VC: getAnalysisStatus(taskId)
            VC->>App: getAnalysisStatus(taskId)
            App->>Redis: getTaskStatus(taskId)
            Redis-->>App: failed
            App-->>VC: AnalysisStatus(failed)
            VC-->>UI: AnalysisStatus(failed)
            UI-->>User: showAnalysisError()
        end
    end
```

### 2.1. Описание последовательности взаимодействия

1. Пользователь выбирает видеофайл или указывает ссылку на видеоматериал. Web UI передаёт данные в `VideoController` методом `createAnalysis(file, videoUrl)`.

2. `VideoController` вызывает `AnalysisApplicationService`, который проверяет входные данные. Если видео некорректно или недоступно, система возвращает ошибку, а интерфейс отображает сообщение пользователю. В противном случае обработка продолжается.

3. `AnalysisApplicationService` сохраняет исходное видео в File Storage и передаёт задачу компоненту `AnalysisTaskPublisher`. Он помещает задачу в Redis, после чего Backend API возвращает пользователю идентификатор задачи и сообщение о начале обработки.

4. `AnalysisTaskConsumer` получает задачу из Redis и передаёт видео компоненту `MediaProcessingService`. Он извлекает аудиодорожку из видео и сохраняет промежуточный аудиофайл в File Storage.

5. `SpeechRecognitionService` преобразует аудио в текст. При успешном распознавании транскрипция передаётся компоненту `ClaimExtractionService`, который выделяет фактические утверждения. В случае ошибки распознавания задача получает статус `failed`.

6. Если утверждения найдены, `ClaimClassificationService` определяет их типы. Далее `EvidenceSearchService` обращается к `SourceRepository` для получения каталога разрешённых источников. `SourceRepository` выполняет запрос к PostgreSQL и возвращает записи из каталога.

7. `EvidenceSearchService` выполняет поиск материалов во внешних источниках, используя полученный каталог. Если поисковый сервис недоступен, обработка продолжается без найденных материалов, а соответствующее предупреждение передаётся дальше.

8. `VerificationService` сопоставляет утверждения с найденными материалами и формирует результаты проверки. При необходимости компонент получает дополнительное содержимое найденных страниц из внешних источников. Если материалы отсутствуют, результат проверки отражает недостаточность доказательств.

9. Если фактические утверждения не найдены, этапы классификации, поиска и проверки пропускаются. Система сохраняет предупреждение об отсутствии утверждений и всё равно формирует отчёт.

10. `ReportGenerationService` формирует итоговый отчёт и сохраняет его во временном файловом хранилище. После этого `AnalysisTaskConsumer` записывает в Redis путь к отчёту и состояние задачи.

11. Пока задача выполняется, Web UI периодически запрашивает её состояние через `VideoController` и `AnalysisApplicationService`. Данные о состоянии извлекаются из Redis. После завершения обработки интерфейс запрашивает отчёт через `ReportController` и `ReportsService`. Отчёт извлекается из File Storage, возвращается в Web UI и отображается пользователю. Пользователь может сохранить его на своё устройство.

### 2.2. Обработка альтернативных сценариев

Диаграмма предусматривает следующие альтернативные ситуации:

- **Некорректное или недоступное видео.** Система возвращает ошибку проверки входных данных. Задача анализа не создаётся.
- **Ошибка распознавания речи.** Задача получает статус `failed`, а пользователю отображается сообщение об ошибке.
- **Отсутствие фактических утверждений.** Проверка доказательств не выполняется, но система формирует отчёт с предупреждением об отсутствии утверждений.
- **Недоступность внешнего поискового сервиса.** Обработка продолжается без найденных материалов. В отчёте указывается, что доказательств недостаточно или поиск не был выполнен.

Таким образом, диаграмма отражает полный цикл выполнения UC-01 [FR-01], включая взаимодействие основных компонентов системы, передачу данных между ними, получение результата и обработку альтернативных сценариев.

### 2.3. Используемые хранилища

В процессе выполнения сценария используются следующие хранилища:

- **Redis** — очередь фоновых задач, состояние выполнения и путь к сформированному отчёту.
- **PostgreSQL** — каталог разрешённых информационных источников.
- **File Storage** — исходные видеофайлы, промежуточные аудиофайлы и временные отчёты.

Результаты анализа хранятся временно и не предполагают ведения постоянной истории проверок.

---

## 3. Модель базы данных (ERD)

При проектировании базы данных необходимо различать структуру PostgreSQL, предусмотренную архитектурой лабораторной работы №2, и расширенную логическую ER-модель, подготовленную для выполнения требования лабораторной работы №3 о наличии не менее пяти сущностей.

### 3.1. Структура PostgreSQL, предусмотренная архитектурой

В архитектуре системы предусмотрена база данных PostgreSQL, содержащая одну таблицу `INFORMATION_SOURCE`. Она предназначена для хранения каталога разрешённых информационных источников, которые используются при поиске доказательств.

Согласно архитектуре C4, разработчик управляет каталогом источников через Web UI. Backend API обрабатывает действия по управлению каталогом, а сведения об источниках хранятся в PostgreSQL. Processing Worker также обращается к базе данных для получения списка разрешённых источников во время анализа видео.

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

### 3.2. Расширенная логическая ER-модель

Для выполнения требования лабораторной работы №3 разработана дополнительная логическая ER-модель, включающая пять сущностей: `VIDEO`, `ANALYSIS`, `CLAIM`, `INFORMATION_SOURCE` и `EVIDENCE`.

Данная модель описывает возможное расширение системы, при котором появится возможность сохранять сведения о видеоматериалах, запусках анализа, выделенных утверждениях и найденных доказательствах.


```mermaid
erDiagram
    VIDEO ||--o{ ANALYSIS : has
    ANALYSIS ||--o{ CLAIM : contains
    CLAIM ||--o{ EVIDENCE : supported_by
    INFORMATION_SOURCE ||--o{ EVIDENCE : publishes

    VIDEO {
        bigint id PK "NOT NULL"
        string original_name "VARCHAR(255), NOT NULL"
        string source_url UK "TEXT, NULL"
        string media_format "VARCHAR(50), NOT NULL"
        datetime uploaded_at "TIMESTAMP, NOT NULL"
    }

    ANALYSIS {
        bigint id PK "NOT NULL"
        bigint video_id FK "BIGINT, NOT NULL"
        string status "VARCHAR(30), NOT NULL"
        datetime started_at "TIMESTAMP, NOT NULL"
        datetime completed_at "TIMESTAMP, NULL"
    }

    CLAIM {
        bigint id PK "NOT NULL"
        bigint analysis_id FK "BIGINT, NOT NULL"
        text claim_text "NOT NULL"
        string claim_type "VARCHAR(50), NOT NULL"
        string verification_status "VARCHAR(50), NOT NULL"
    }

    INFORMATION_SOURCE {
        int id PK "INTEGER, NOT NULL"
        string name "VARCHAR(255), NOT NULL"
        string url UK "TEXT, NOT NULL"
        string country "VARCHAR(100), NOT NULL"
        string language "VARCHAR(50), NOT NULL"
        decimal reliability_score "NUMERIC(3,2), NOT NULL"
    }

    EVIDENCE {
        bigint id PK "NOT NULL"
        bigint claim_id FK "BIGINT, NOT NULL"
        int source_id FK "INTEGER, NOT NULL"
        text evidence_url "NOT NULL"
        text excerpt "NULL"
        string evidence_polarity "VARCHAR(30), NOT NULL"
    }
```

### 3.3. Описание сущностей

| Сущность | Назначение |
|---|---|
| `VIDEO` | Хранит сведения об исходном видеоматериале: название файла, ссылку, формат и дату загрузки. |
| `ANALYSIS` | Хранит сведения о запуске анализа видео, его состоянии и времени выполнения. |
| `CLAIM` | Хранит фактические утверждения, выделенные из транскрипции, их типы и статусы проверки. |
| `INFORMATION_SOURCE` | Хранит каталог разрешённых информационных источников и оценки их надёжности. |
| `EVIDENCE` | Хранит найденные материалы, связанные с проверяемыми утверждениями и информационными источниками. |

### 3.4. Связи между сущностями

В ER-модели предусмотрены следующие связи и кратности:

- `VIDEO 1 — 0..* ANALYSIS`: одному видеоматериалу может соответствовать ноль или несколько запусков анализа. Каждый запуск анализа относится к одному видеоматериалу.
- `ANALYSIS 1 — 0..* CLAIM`: один запуск анализа может содержать ноль или несколько утверждений. Каждое утверждение относится к одному запуску анализа.
- `CLAIM 1 — 0..* EVIDENCE`: одному утверждению может соответствовать ноль или несколько найденных материалов. Каждый материал связан с одним утверждением.
- `INFORMATION_SOURCE 1 — 0..* EVIDENCE`: один информационный источник может предоставить ноль или несколько материалов. Каждый материал связан с одним источником.

Таким образом, между сущностями `CLAIM` и `INFORMATION_SOURCE` формируется связь многие-ко-многим, реализованная через промежуточную сущность `EVIDENCE`.

В модели предусмотрены первичные ключи `PK`, обеспечивающие уникальную идентификацию записей, и внешние ключи `FK`, связывающие записи разных сущностей. Обязательные поля обозначены ограничением `NOT NULL`, а уникальные — `UNIQUE`.

Поле `source_url` сущности `VIDEO` допускает значение `NULL`, поскольку видеоматериал может быть загружен непосредственно с устройства пользователя, без указания ссылки. Для непустых значений предусмотрено ограничение уникальности.

### 3.5. Обоснование выбранной модели

Структура PostgreSQL, предусмотренная архитектурой лабораторной работы №2, ограничена одной таблицей `INFORMATION_SOURCE` и соответствует текущему составу хранимых данных системы.

Дополнительная логическая ER-модель демонстрирует возможное расширение системы при появлении требования сохранять историю анализов, выделенные утверждения и найденные доказательства. Её остальные сущности имеют проектный характер и не входят в текущую физическую схему PostgreSQL. Таким образом, учебная модель из пяти сущностей не противоречит архитектуре, разработанной в лабораторной работе №2.

 ---
 
## 4. Реализация сквозного сценария и применение принципов KISS, YAGNI, DRY, SOLID

В качестве сквозного среза рассматривается UC-01: принять видео, поставить задачу в очередь, обработать видео в Worker, получить источники из PostgreSQL, проверить утверждения и вернуть временный отчёт пользователю.

Ниже показаны проектируемые фрагменты кода на Python. Они иллюстрируют взаимодействие слоёв и применение принципов. Для полноценного запуска необходимо добавить конкретные адаптеры Celery, SQLAlchemy, FFmpeg, faster-whisper и внешнего поиска, а также конфигурацию приложения.

### 4.1. KISS — Keep It Simple

**Где:** `src/worker/services/media_processing.py`.

```python
from pathlib import Path
import subprocess


def extract_audio(video_path: Path, audio_path: Path) -> None:
    """Извлекает аудиодорожку из видео с помощью FFmpeg."""
    subprocess.run(
        [
            "ffmpeg",
            "-y",
            "-i", str(video_path),
            "-vn",
            "-acodec", "pcm_s16le",
            str(audio_path),
        ],
        check=True,
        capture_output=True,
    )
```

**Что даёт:** метод выполняет одну понятную операцию и использует FFmpeg напрямую. Для базового сценария не вводится дополнительный слой абстракций, который не приносит практической пользы. В рабочей реализации перед вызовом необходимо проверять, что `video_path` указывает на файл, сохранённый приложением, а пути формируются сервером, а не принимаются как произвольные команды от пользователя.

### 4.2. YAGNI — You Aren’t Gonna Need It

**Где:** решение не создавать постоянную историю анализов в текущей версии.

```python
from pathlib import Path


def save_temporary_report(report_path: Path, content: str) -> Path:
    """Сохраняет сформированный отчёт во временное файловое хранилище."""
    report_path.write_text(content, encoding="utf-8")
    return report_path
```

**Что даёт:** текущие требования не предусматривают личные кабинеты и историю проверок. Поэтому не создаются таблицы для пользователей, транскрипций, утверждений и отчётов в фактической PostgreSQL. Это сокращает объём первой версии. Временные файлы должны удаляться по установленному сроку хранения.

### 4.3. DRY — Don’t Repeat Yourself

**Где:** `src/worker/validation.py`.

```python
from pathlib import Path


SUPPORTED_VIDEO_SUFFIXES = {".mp4", ".mov", ".mkv"}


def validate_video_file(path: Path, max_size_bytes: int) -> None:
    """Единая проверка существования, формата и размера видео."""
    if not path.is_file():
        raise ValueError("Видеофайл не найден")

    if path.suffix.lower() not in SUPPORTED_VIDEO_SUFFIXES:
        raise ValueError("Формат видео не поддерживается")

    if path.stat().st_size > max_size_bytes:
        raise ValueError("Размер видео превышает допустимый")
```

**Что даёт:** правила проверки видео находятся в одном месте и могут повторно использоваться при обработке загруженных файлов. Если список форматов или ограничение размера изменится, не потребуется исправлять одинаковые проверки в нескольких компонентах.

### 4.4. SRP — Single Responsibility Principle

**Где:** `src/worker/services/claim_extraction.py` и `src/worker/services/claim_classification.py`.

```python
class ClaimExtractionService:
    def extract(self, transcript: str) -> list[str]:
        """Выделяет фактические утверждения из транскрипции."""
        # Здесь вызывается выбранная NLP-модель.
        raise NotImplementedError


class ClaimClassificationService:
    def classify(self, claims: list[str]) -> list[dict]:
        """Определяет тип каждого выделенного утверждения."""
        # Здесь выполняется классификация утверждений.
        raise NotImplementedError
```

**Что даёт:** извлечение утверждений и определение их типов — разные обязанности. Изменение модели классификации не требует переписывать алгоритм извлечения утверждений.

### 4.5. OCP — Open/Closed Principle

**Где:** `src/worker/classifiers/base.py`.

```python
from abc import ABC, abstractmethod


class ClaimClassifier(ABC):
    @abstractmethod
    def classify(self, claim: str) -> str:
        """Возвращает категорию фактического утверждения."""
        raise NotImplementedError


class RuleBasedClassifier(ClaimClassifier):
    def classify(self, claim: str) -> str:
        # Упрощённый пример реализации.
        if any(char.isdigit() for char in claim):
            return "quantitative"
        return "event"
```

**Что даёт:** новые способы классификации можно добавлять отдельными реализациями `ClaimClassifier`, не изменяя код, который использует этот контракт. Например, позднее можно добавить классификатор на основе ML-модели.

### 4.6. LSP — Liskov Substitution Principle

**Где:** `src/worker/classifiers/base.py`.

```python
class KeywordClassifier(ClaimClassifier):
    def classify(self, claim: str) -> str:
        if any(char.isdigit() for char in claim):
            return "quantitative"
        return "event"


def classify_claim(
    classifier: ClaimClassifier,
    claim: str,
) -> str:
    return classifier.classify(claim)
```

**Что даёт:** `KeywordClassifier` можно передать в `classify_claim` вместо любого другого объекта, реализующего `ClaimClassifier`. Реализация соблюдает общий контракт: принимает текст утверждения и возвращает строковую категорию. Подстановка не должна менять ожидаемое поведение вызывающего кода.

### 4.7. ISP — Interface Segregation Principle

**Где:** `src/worker/interfaces/storage.py`.

```python
from pathlib import Path
from typing import Protocol


class VideoStorage(Protocol):
    def get_video(self, video_id: str) -> Path:
        ...


class ReportStorage(Protocol):
    def save_report(self, task_id: str, content: str) -> Path:
        def_unused = None
```

**Что даёт:** компоненту, которому требуется только получить видео, не нужно зависеть от операций сохранения отчёта. Разделение контрактов позволяет предоставлять каждому компоненту только необходимые ему операции.

### 4.8. DIP — Dependency Inversion Principle

**Где:** `src/worker/services/evidence_search.py`.

```python
from typing import Protocol


class SourceRepository(Protocol):
    def get_allowed_sources(self) -> list[dict]:
        ...


class EvidenceSearchService:
    def __init__(self, source_repository: SourceRepository):
        self._source_repository = source_repository

    def get_sources_for_search(self) -> list[dict]:
        return self._source_repository.get_allowed_sources()
```

**Что даёт:** логика поиска зависит от абстракции `SourceRepository`, а не от конкретного подключения к PostgreSQL. Реальную реализацию репозитория можно заменить тестовой заглушкой, не изменяя `EvidenceSearchService`.

### 4.9. Сквозной пример взаимодействия слоёв

Следующий упрощённый пример показывает, как Backend API передаёт задачу Worker, а Worker использует сервисы предметной области. Конкретные адаптеры и интеграции должны быть добавлены при реализации.

```python
# Backend API: src/api/services/analysis_service.py

class AnalysisService:
    def __init__(self, video_storage, task_publisher):
        self.video_storage = video_storage
        self.task_publisher = task_publisher

    def create_analysis(self, uploaded_file) -> str:
        video_path = self.video_storage.save_video(uploaded_file)
        return self.task_publisher.publish(video_path)
```

```python
# Worker: src/worker/services/analysis_pipeline.py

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
    ):
        self.media_service = media_service
        self.speech_service = speech_service
        self.extraction_service = extraction_service
        self.classification_service = classification_service
        self.search_service = search_service
        self.verification_service = verification_service
        self.report_service = report_service

    def run(self, task_id: str, video_path: str) -> str:
        audio_path = self.media_service.prepare_audio(video_path)
        transcript = self.speech_service.transcribe(audio_path)
        claims = self.extraction_service.extract(transcript)
        classified = self.classification_service.classify(claims)
        evidence = self.search_service.find_evidence(classified)
        results = self.verification_service.verify(classified, evidence)
        return self.report_service.generate(task_id, results)
```

В этом примере `AnalysisService` относится к прикладному слою Backend API, а `AnalysisPipeline` координирует компоненты Worker. Сами специализированные сервисы выполняют отдельные операции. Такой подход поддерживает SRP и DIP и соответствует компонентной модели из раздела 1. Код является проектируемым каркасом: перед запуском необходимо реализовать методы сервисов, хранилища и публикации задач.

### 4.10. Сводная таблица принципов

| Принцип | Где применён | Фрагмент кода / модуль | Что даёт |
|---|---|---|---|
| KISS | Извлечение аудио | `media_processing.py`, `extract_audio()` | Простая реализация одной операции через FFmpeg |
| YAGNI | Хранение результата | `save_temporary_report()` и решение не создавать историю анализов | Не реализуются функции, которых нет в текущих требованиях |
| DRY | Проверка видео | `validation.py`, `validate_video_file()` | Единые правила валидации без дублирования |
| SRP | Извлечение и классификация утверждений | `claim_extraction.py`, `claim_classification.py` | Каждый сервис отвечает за одну задачу |
| OCP | Расширение классификаторов | `classifiers/base.py` | Новые классификаторы добавляются через общий контракт |
| LSP | Подстановка реализации классификатора | `KeywordClassifier` | Реализация может заменять базовый контракт без изменения вызывающего кода |
| ISP | Разделение доступа к файлам | `interfaces/storage.py` | Компоненты зависят только от нужных им операций |
| DIP | Доступ к каталогу источников | `evidence_search.py`, `SourceRepository` | Бизнес-логика не зависит от конкретной БД |

---

## 5. Дополнительные принципы разработки

### 5.1. BDUF — Big Design Up Front

**Применимость в проекте:** до начала реализации уже определены функциональные требования, контейнеры, компоненты и основной сценарий взаимодействия. Это необходимо, поскольку обработка видео включает несколько последовательно связанных этапов и внешние интеграции.

**Заключение: частично применяем.** Предварительно проектируем основные компоненты и контракты, но не пытаемся детально спроектировать каждую техническую мелочь до проверки моделей распознавания и поиска. Это снижает риск проектирования функций, которые затем придётся менять после экспериментов.

### 5.2. SoC — Separation of Concerns

**Применимость в проекте:** интерфейс отвечает за взаимодействие с пользователем; Backend API — за приём запроса, валидацию и выдачу результата; Processing Worker — за обработку видео и проверку утверждений; репозиторий — за чтение каталога источников.

**Заключение: применяем.** Разделение ответственности уже отражено в контейнерной и компонентной архитектуре и упрощает тестирование и замену отдельных частей системы.

### 5.3. MVP — Minimum Viable Product

**Применимость в проекте:** первая версия должна поддерживать один основной сценарий UC-01: загрузка видео, извлечение аудио, распознавание речи, выделение и классификация утверждений, поиск по ограниченному каталогу источников, формирование статусов и отчёта.

**Заключение: применяем.** В первую версию не включаются личные кабинеты, история анализов, совместная работа пользователей и постоянное хранение отчётов, поскольку эти функции не требуются для проверки основной идеи системы.

### 5.4. PoC — Proof of Concept

**Применимость в проекте:** до разработки полного приложения следует провести небольшой эксперимент: взять одно видео, получить транскрипцию, выделить несколько утверждений, выполнить поиск по одному или нескольким разрешённым источникам и сформировать пробный отчёт.

**Заключение: применяем как предварительный этап.** PoC позволит проверить техническую реализуемость ключевой цепочки и оценить качество распознавания речи, извлечения утверждений и поиска доказательств до разработки всего интерфейса и инфраструктуры.

---

## 6. Заключение

В работе выбран вариант использования UC-01 [FR-01] «Загрузка и анализ видеоматериала» из лабораторной работы №1. Для детализации использованы контейнер Processing Worker и его компоненты из C4-модели лабораторной работы №2. Диаграмма последовательности показывает полный путь запроса от пользователя через Web UI и Backend API до фоновой обработки, доступа к файловому хранилищу и PostgreSQL, поиска внешних материалов и возврата отчёта.

В модели данных отдельно представлены фактическая структура PostgreSQL, содержащая каталог разрешённых источников, и дополнительная логическая ER-модель из пяти сущностей, предназначенная для демонстрации возможного расширения системы. Эти модели не смешиваются: дополнительные сущности не объявляются частью текущей реализации.

На примерах проектируемого кода рассмотрены KISS, YAGNI, DRY и принципы SOLID. Для проекта также обоснованы решения по применению BDUF, SoC, MVP и PoC. Приведённые фрагменты кода являются основой для последующей реализации и должны быть перенесены в проект, дополнены и проверены перед тем, как работа будет представлена как реализованная.
