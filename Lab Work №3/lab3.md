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

В этом разделе используются диаграммы контейнеров и компонентов из лабораторной работы №2. На диаграмме контейнеров необходимо визуально выделить контейнер **Processing Worker**. На диаграмме компонентов необходимо выделить компоненты, для которых в разделе 4 приводятся проектируемые фрагменты кода.

### 1.1. Диаграмма контейнеров

Вставить актуальную диаграмму C4-L2 из ЛР2:

`docs/c4/02-containers.png`

**Детализируемый контейнер — Processing Worker.** Он выбран потому, что в нём выполняется основная последовательность обработки видеоматериала: извлечение аудио, распознавание речи, выделение и классификация утверждений, поиск материалов, проверка и формирование отчёта.

Архитектурные решения сохраняются такими же, как в ЛР2:
- Web UI — веб-интерфейс на React и TypeScript;
- Backend API — API на Python и FastAPI;
- Processing Worker — фоновая обработка на Python и Celery;
- Redis — брокер задач Celery и хранилище результата/состояния фоновой задачи;
- PostgreSQL — каталог разрешённых информационных источников;
- локальное файловое хранилище — исходное видео, промежуточное аудио и временный отчёт;
- внешние информационные ресурсы — источники, к которым выполняются поисковые запросы.

PostgreSQL в фактической архитектуре содержит только каталог источников. Транскрипция, утверждения, результаты поиска и отчёт не сохраняются в PostgreSQL.

### 1.2. Диаграмма компонентов

Вставить актуальную диаграмму компонентов контейнера Processing Worker из ЛР2:

`docs/c4/04-components-worker.png`

На диаграмме должны быть явно выделены следующие компоненты, которые рассматриваются в программном примере:

| Компонент C4 | Назначение | Связанные требования ЛР1 | Проектируемый модуль |
|---|---|---|---|
| `AnalysisTaskConsumer` | Получает задачу анализа и запускает конвейер | FR-01–FR-12 | `src/worker/tasks.py` |
| `MediaProcessingService` | Проверяет/обрабатывает медиа и извлекает аудио | FR-02, FR-03 | `src/worker/services/media_processing.py` |
| `SpeechRecognitionService` | Преобразует аудио в текст | FR-04 | `src/worker/services/speech_recognition.py` |
| `ClaimExtractionService` | Выделяет фактические утверждения | FR-05 | `src/worker/services/claim_extraction.py` |
| `ClaimClassificationService` | Классифицирует утверждения | FR-06 | `src/worker/services/claim_classification.py` |
| `EvidenceSearchService` | Ищет материалы в разрешённых источниках | FR-07 | `src/worker/services/evidence_search.py` |
| `SourceRepository` | Читает каталог разрешённых источников из PostgreSQL | FR-08 | `src/worker/repositories/source_repository.py` |
| `VerificationService` | Сопоставляет утверждения с материалами и определяет статус | FR-09, FR-10 | `src/worker/services/verification.py` |
| `ReportGenerationService` | Формирует временный итоговый отчёт | FR-12 | `src/worker/services/report_generation.py` |

`FR-11` реализуется на уровне представления результата: сведения об обосновании и использованных источниках включаются в отчёт компонентами проверки и формирования отчёта, а Backend API и Web UI обеспечивают их выдачу и просмотр. `FR-13` выполняется разработчиком непосредственно через СУБД, без отдельного веб-интерфейса управления каталогом. `FR-14` обеспечивается выдачей сформированного отчёта для просмотра или скачивания.

---

## 2. Диаграмма последовательности

Диаграмма описывает UC-01 [FR-01] «Загрузка и анализ видеоматериала». В ней используются реальные контейнеры и компоненты, указанные в C4-модели. Для каждого вызова приведено имя метода или API-операции с параметрами. Ответы показаны обратными стрелками. Альтернативная ветвь `alt` обрабатывает некорректный видеоматериал.

Исходный текст диаграммы: `docs/sequence.mmd`.

```mermaid
sequenceDiagram
    autonumber
    actor User as Пользователь
    participant UI as Web UI
    participant API as Backend API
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

    User->>UI: selectVideo(file) / submitVideoUrl(url)
    UI->>API: createAnalysis(file, videoUrl)
    API->>API: validateVideo(file, videoUrl)
    alt Видео некорректно или недоступно
        API-->>UI: ValidationError(code, message)
        UI-->>User: showError(message)
    else Видео прошло проверку
        API->>FS: saveVideo(file, videoUrl)
        FS-->>API: videoPath
        API->>Redis: enqueueAnalysis(videoPath)
        Redis-->>API: taskId
        API-->>UI: AnalysisAccepted(taskId)
        UI-->>User: showProcessing(taskId)

        Redis->>Consumer: receiveTask(taskId, videoPath)
        Consumer->>Media: prepareAudio(videoPath)
        Media->>FS: readVideo(videoPath)
        FS-->>Media: videoBytes
        Media->>Media: extractAudio(videoBytes)
        Media->>FS: saveAudio(audioBytes)
        FS-->>Media: audioPath
        Media-->>Consumer: AudioPrepared(audioPath)

        Consumer->>ASR: transcribe(audioPath, language="ru")
        ASR-->>Consumer: Transcript(text, segments)

        Consumer->>Extract: extractClaims(transcript)
        Extract-->>Consumer: claims

        Consumer->>Classify: classifyClaims(claims)
        Classify-->>Consumer: classifiedClaims

        Consumer->>Search: findEvidence(classifiedClaims)
        Search->>Repo: getAllowedSources()
        Repo->>DB: selectAllowedSources()
        DB-->>Repo: sourceRecords
        Repo-->>Search: allowedSources
        Search->>External: searchClaims(classifiedClaims, allowedSources)
        External-->>Search: evidenceItems
        Search-->>Consumer: evidenceItems

        Consumer->>Verify: verifyClaims(classifiedClaims, evidenceItems)
        Verify-->>Consumer: verificationResults

        Consumer->>Report: generateReport(taskId, verificationResults)
        Report->>FS: saveTemporaryReport(taskId, reportContent)
        FS-->>Report: reportPath
        Report-->>Consumer: reportPath
        Consumer->>Redis: storeTaskResult(taskId, reportPath, status="completed")
        Redis-->>Consumer: resultStored

        loop Пока задача не завершена
            UI->>API: getAnalysisStatus(taskId)
            API->>Redis: getTaskStatus(taskId)
            Redis-->>API: status
            API-->>UI: AnalysisStatus(status)
        end
        UI->>API: getAnalysisReport(taskId)
        API->>Redis: getTaskResult(taskId)
        Redis-->>API: reportPath
        API->>FS: readReport(reportPath)
        FS-->>API: reportContent
        API-->>UI: AnalysisReport(reportContent)
        UI-->>User: displayReport(reportContent)
        User->>UI: downloadReport()
        UI-->>User: reportFile
    end
```

### 2.1. Пояснение к диаграмме

1. Пользователь выбирает локальный видеофайл или указывает ссылку. Web UI передаёт данные в Backend API методом `createAnalysis(file, videoUrl)`.
2. Backend API проверяет входные параметры. Если видео не прошло проверку, API возвращает ошибку, а интерфейс показывает её пользователю. Задача в очередь не отправляется.
3. Если видео корректно, API сохраняет его в File Storage, публикует фоновую задачу в Redis и возвращает идентификатор задачи.
4. `AnalysisTaskConsumer` получает задачу и вызывает `MediaProcessingService`, который читает видео, извлекает аудио и сохраняет промежуточный аудиофайл.
5. `SpeechRecognitionService` преобразует аудио в текст. Далее `ClaimExtractionService` выделяет фактические утверждения, а `ClaimClassificationService` определяет их типы.
6. `EvidenceSearchService` запрашивает у `SourceRepository` каталог разрешённых источников. Репозиторий читает записи из PostgreSQL. Поиск выполняется только в пределах полученного каталога.
7. `VerificationService` сопоставляет утверждения и найденные материалы и формирует статусы проверки с обоснованиями.
8. `ReportGenerationService` формирует отчёт и сохраняет его во временном файловом хранилище. `AnalysisTaskConsumer` записывает результат и состояние задачи в Redis.
9. Web UI периодически запрашивает состояние задачи у Backend API. После завершения пользователь запрашивает отчёт; API получает путь к нему из Redis, читает файл из File Storage и возвращает содержимое интерфейсу.

**Примечание об ошибках:** кроме показанной альтернативы некорректного видео, при реализации необходимо обработать ошибку распознавания речи, отсутствие выделенных утверждений и недоступность внешнего поискового сервиса. В этих случаях задача должна завершаться контролируемым статусом ошибки или неполного результата, а пользователь должен получать понятное сообщение.

---

## 3. Модель базы данных (ERD)

В проекте следует различать **фактическую структуру PostgreSQL, принятую в архитектуре ЛР2**, и **расширенную учебную ER-модель**, подготовленную для выполнения требования ЛР3 о пяти сущностях.

### 3.1. Фактически используемая база данных

В реальной архитектуре PostgreSQL содержит одну таблицу `INFORMATION_SOURCE`. Она хранит каталог разрешённых информационных источников. Разработчик управляет записями непосредственно средствами СУБД.

| Поле | Тип данных | Ограничения |
|---|---|---|
| `id` | `INTEGER` | PK, NOT NULL |
| `name` | `VARCHAR(255)` | NOT NULL |
| `url` | `TEXT` | NOT NULL, UNIQUE |
| `country` | `VARCHAR(100)` | NOT NULL |
| `language` | `VARCHAR(50)` | NOT NULL |
| `reliability_score` | `NUMERIC(3,2)` | NOT NULL |

Эта таблица является частью фактической архитектуры приложения. Транскрипции, утверждения, результаты проверки и отчёты в ней не хранятся.

### 3.2. Дополнительная логическая ER-модель из пяти сущностей

Для выполнения учебного требования о минимуме пяти сущностей разработана отдельная логическая модель данных. Она показывает, как могла бы выглядеть реляционная структура, если бы в будущем система стала сохранять историю анализов и результаты проверки. **Эта модель не является текущей схемой PostgreSQL и не должна трактоваться как уже реализованная часть приложения.**

Исходный текст: `docs/erd.mmd`.

```mermaid
erDiagram
    VIDEO ||--o{ ANALYSIS : "имеет"
    ANALYSIS ||--o{ CLAIM : "содержит"
    CLAIM ||--o{ EVIDENCE : "подтверждается"
    INFORMATION_SOURCE ||--o{ EVIDENCE : "публикует"

    VIDEO {
        BIGINT id PK "NOT NULL"
        VARCHAR original_name "NOT NULL"
        TEXT source_url "NULL, UNIQUE"
        VARCHAR media_format "NOT NULL"
        TIMESTAMP uploaded_at "NOT NULL"
    }

    ANALYSIS {
        BIGINT id PK "NOT NULL"
        BIGINT video_id FK "NOT NULL"
        VARCHAR status "NOT NULL"
        TIMESTAMP started_at "NOT NULL"
        TIMESTAMP completed_at "NULL"
    }

    CLAIM {
        BIGINT id PK "NOT NULL"
        BIGINT analysis_id FK "NOT NULL"
        TEXT claim_text "NOT NULL"
        VARCHAR claim_type "NOT NULL"
        VARCHAR verification_status "NOT NULL"
    }

    INFORMATION_SOURCE {
        BIGINT id PK "NOT NULL"
        VARCHAR name "NOT NULL"
        TEXT url "NOT NULL, UNIQUE"
        VARCHAR country "NOT NULL"
        VARCHAR language "NOT NULL"
        NUMERIC reliability_score "NOT NULL"
    }

    EVIDENCE {
        BIGINT id PK "NOT NULL"
        BIGINT claim_id FK "NOT NULL"
        BIGINT source_id FK "NOT NULL"
        TEXT evidence_url "NOT NULL"
        TEXT excerpt "NULL"
        VARCHAR evidence_polarity "NOT NULL"
    }
```

**Пояснение связей и кратностей:**

- `VIDEO 1 — 0..* ANALYSIS`: один видеоматериал может иметь ноль или несколько запусков анализа; каждый запуск анализа относится к одному видео.
- `ANALYSIS 1 — 0..* CLAIM`: один анализ может не выявить утверждений или выявить несколько; каждое утверждение относится к одному анализу.
- `CLAIM 1 — 0..* EVIDENCE`: для утверждения может быть найдено ноль или несколько материалов; каждый материал в данной модели связан с одним утверждением.
- `INFORMATION_SOURCE 1 — 0..* EVIDENCE`: один источник может предоставить ноль или несколько материалов; каждый материал связан с одним источником.

Связь между `CLAIM` и `INFORMATION_SOURCE` фактически является связью многие-ко-многим, реализованной через промежуточную сущность `EVIDENCE`. В расширенной модели поля `source_url` у `VIDEO` допускают отсутствие значения, поскольку видео может быть загружено с устройства, а не получено по ссылке. Уникальность `source_url` относится только к непустым значениям и при реализации должна быть задана соответствующим ограничением БД.

**Обоснование двух моделей.** Фактическая база проекта остаётся небольшой и соответствует архитектуре ЛР2: PostgreSQL используется только для каталога разрешённых источников. Дополнительная ER-модель демонстрирует возможное расширение системы при появлении требования хранить историю анализов, утверждения и доказательства; для текущей версии её таблицы создавать не требуется.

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
