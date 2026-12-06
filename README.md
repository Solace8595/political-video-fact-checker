# Лабораторная работа №2

Отчёт: [`LAB_2_REPORT.md`](./LAB_2_REPORT.md).

## Диаграммы C4

### 1. System Context

![System Context](./docs/c4/01-context.png)

### 2. Containers

![Containers](./docs/c4/02-containers.png)

### 3. Components — Backend API

![Components API](./docs/c4/03-components-api.png)

### 4. Components — Processing Worker

![Components Worker](./docs/c4/04-components-worker.png)

## Исходники и генерация PNG

В каталоге `docs/c4` находятся исходники четырёх диаграмм в формате `.puml`.

Для генерации PNG установите Java и PlantUML, затем из каталога `Lab Work №2` выполните:

```bash
plantuml -tpng docs/c4/01-context.puml
plantuml -tpng docs/c4/02-containers.puml
plantuml -tpng docs/c4/03-components-api.puml
plantuml -tpng docs/c4/04-components-worker.puml
```

Команды создадут PNG рядом с исходниками. Диаграммы используют C4-PlantUML; при первом рендеринге требуется доступ к GitHub для загрузки библиотеки.
