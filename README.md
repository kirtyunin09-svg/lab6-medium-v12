# Лабораторная работа № 6. CSS Grid Layout — Продвинутый уровень

**Вариант 12.** Панель управления производственной линией: этапы, датчики, брак.

## Цель работы

Создать полноценный интерфейс панели оператора на CSS Grid: каркас из 8–12
областей через `grid-template-areas`, собственные именованные линии,
`grid-auto-flow: dense` для плотной упаковки виджетов разного размера,
`grid-column: span n` для виджетов-«кирпичей», обосновать архитектуру сетки,
продемонстрировать `minmax(160px, 1fr)` и `minmax(min-content, max-content)`.

## Предметная область

Панель управления производственной линией Л-12: шапка, навигация по этапам,
этапы линии, датчики, брак, панель управления, журнал событий, телеметрия,
KPI, подвал.

## Структура проекта

```
lab6-adv-production-line/
├── css/
│   └── styles.css
├── index.html
└── README.md
```

## Запуск

1. Клонировать репозиторий:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd lab6-adv-production-line
   ```
2. Открыть `index.html` в браузере.

## Реализованные блоки (10 областей)

| № | Блок | Класс | Область | Технология |
|---|------|-------|---------|------------|
| 1 | Шапка | `.line__header` | `header` | Grid + Flexbox |
| 2 | Навигация | `.line__nav` | `nav` | Grid + Flexbox-колонка |
| 3 | Этапы | `.line__stages` | `stages` | Grid + `dense` + `span` |
| 4 | Датчики | `.line__sensors` | `sensors` | Grid + `auto-fit` |
| 5 | Брак | `.line__defects` | `defects` | Grid + `minmax(min-content, max-content)` |
| 6 | Управление | `.line__control` | `control` | Grid + Flexbox-колонка |
| 7 | Журнал | `.line__log` | `log` | Grid + Flexbox-колонка |
| 8 | Телеметрия | `.line__telemetry` | `telemetry` | Grid + именованные линии |
| 9 | KPI | `.line__kpi` | `kpi` | Grid + Flexbox |
| 10 | Подвал | `.line__footer` | `footer` | Grid |

## Каркас сетки

```css
.line {
    display: grid;
    grid-template-columns:
        [nav-start] var(--nav-width) [nav-end]
        [main-start] 1fr [main-end]
        [control-start] var(--control-width) [control-end];
    grid-template-rows:
        [header-start] auto [header-end]
        [main-row-start] 1fr [main-row-end]
        [bottom-start] auto [bottom-end]
        [footer-start] auto [footer-end];
    grid-template-areas:
        "header  header   header"
        "nav     stages   control"
        "nav     sensors  control"
        "nav     defects  control"
        "nav     telemetry control"
        "nav     kpi      control"
        "nav     log      control"
        "footer  footer   footer";
    gap: var(--gap);
}
```

## Архитектура сетки (обоснование)

| Параметр | Значение | Обоснование |
|----------|----------|-------------|
| Колонок | 3 | Фиксированная навигация слева, гибкая рабочая область, фиксированная панель управления справа |
| Строк | 4 явных + неявные | Шапка, основная зона, нижняя зона, подвал; неявные строки создаются для каждого виджета в основной зоне |
| Именованные линии | `nav-start/nav-end`, `main-start/main-end`, `control-start/control-end`, `header-start/header-end`, `footer-start/footer-end` | Упрощают позиционирование и читаемость |
| `minmax(160px, 1fr)` | `.stages-grid` | Адаптивные «кирпичи» с минимальной шириной 160 px |
| `minmax(min-content, max-content)` | `.defects-grid` | Бейджи брака по содержимому |
| `grid-auto-flow: dense` | `.stages-grid` | Плотная упаковка виджетов разного размера |
| `grid-column: span 2` / `grid-row: span 2` | `.stage-card--wide` / `--tall` | Виджеты-«кирпичи» |

### Масштабирование

- Ширина колонок задаётся переменными `--nav-width` и `--control-width` —
  изменение в одном месте масштабирует весь каркас.
- Средняя колонка `1fr` забирает всё свободное пространство.
- Внутренние сетки используют `auto-fit` / `minmax()`, поэтому перестраиваются
  без медиазапросов при сужении окна.

## Схема сетки с нумерацией линий

```
Колонки:
  1 (nav-start) ── 2 (nav-end / main-start) ── 3 (main-end / control-start) ── 4 (control-end)

Строки:
  1 (header-start) ── 2 (header-end / main-row-start)
  ── 3 (main-row-end / bottom-start)
  ── 4 (bottom-end / footer-start)
  ── 5 (footer-end)
```

Именованные линии: `nav-start`, `nav-end`, `main-start`, `main-end`,
`control-start`, `control-end`, `header-start`, `header-end`, `main-row-start`,
`main-row-end`, `bottom-start`, `bottom-end`, `footer-start`, `footer-end`.

## Применённые свойства Grid

| Свойство | Где применено | Значение |
|----------|---------------|----------|
| `grid-template-areas` | `.line` | Карта из 8 строк, 3 колонки, 10 областей |
| Именованные линии | `.line`, `.telemetry-bar` | `[nav-start] ... [nav-end]` и др. |
| `repeat()` + `minmax(160px, 1fr)` | `.stages-grid` | Адаптивные «кирпичи» |
| `repeat()` + `auto-fit` | `.sensors-grid` | `repeat(auto-fit, minmax(120px, 1fr))` |
| `minmax(min-content, max-content)` | `.defects-grid` | Бейджи по содержимому |
| `fit-content()` | `.telemetry-bar` | `minmax(120px, fit-content(240px))` |
| `grid-auto-flow: dense` | `.stages-grid` | Плотная упаковка |
| `grid-auto-rows` | `.stages-grid` | `minmax(88px, auto)` |
| `grid-column: span 2` | `.stage-card--wide` | Широкие этапы |
| `grid-row: span 2` | `.stage-card--tall` | Высокие этапы |
| `gap` | все сетки | `var(--gap)` = 12px |

## Сочетание Grid и Flexbox

| Компонент | Grid | Flexbox |
|-----------|------|---------|
| `.line` (каркас) | ✔ `grid-template-areas` | — |
| `.line__header` | ✔ область | ✔ строка «заголовок — статус» |
| `.line__nav` | ✔ область | ✔ колонка ссылок |
| `.stages-grid` | ✔ `dense` + `span` | — |
| `.stage-card` | — | ✔ колонка «название — мета» |
| `.sensors-grid` | ✔ `auto-fit` | — |
| `.sensor-card` | — | ✔ колонка «имя — значение» |
| `.defects-grid` | ✔ `minmax(min-content, max-content)` | — |
| `.line__control` | ✔ область | ✔ колонка кнопок |
| `.log-list` | ✔ область | ✔ колонка событий |
| `.telemetry-bar` | ✔ именованные линии | — |
| `.kpi-grid` | — | ✔ строка карточек KPI |
| `.line__footer` | ✔ область | — |

## Оформление кода

- Отступ — 4 пробела, каждое объявление на отдельной строке.
- БЭМ: `line__header`, `stage-card--wide`, `sensor-card--alarm`, `kpi-card__value`.
- CSS-переменные в `:root`: `--gap`, `--nav-width`, `--control-width`, цвета.
- Комментарии-заголовки: `/* ====== Этапы: Grid + dense + span ====== */`.
- Единый порядок свойств: позиционирование → сетка → типографика → цвета.

## Проверка результата

1. Каркас соответствует «карте» областей: шапка и подвал на всю ширину,
   слева — навигация, справа — панель управления, в центре — виджеты.
2. Этапы линии плотно упаковываются благодаря `grid-auto-flow: dense`,
   широкие и высокие карточки занимают несколько ячеек (`span`).
3. Датчики перестраиваются без медиазапросов (`auto-fit`).
4. Бейджи брака имеют ширину по содержимому
   (`minmax(min-content, max-content)`).
5. Телеметрия использует именованные линии `t-start`, `t-mid`, `t-end`.
6. F12 → Elements → кнопка **grid** у `.line` показывает имена областей;
   в панели Layout включены номера линий — видно `nav-start`, `main-start`,
   `control-start` и т. д.

## Скриншоты

> Вставить скриншоты страницы, Grid Inspector с номерами линий и схему сетки.

![Панель управления производственной линией](docs/screenshot-page.png)

![Grid Inspector: номера линий и имена областей](docs/screenshot-grid-inspector-lines.png)

![Схема сетки с нумерацией линий](docs/screenshot-grid-scheme.png)

## Размещение в репозитории

```bash
git init
git add .
git commit -m "Лабораторная 6 (продвинутый): HTML-разметка панели линии"
git commit -m "Каркас на 10 областей и именованных линиях"
git commit -m "Этапы: grid-auto-flow: dense и span-кирпичи"
git commit -m "Датчики: auto-fit; брак: minmax(min-content, max-content)"
git commit -m "Оформлен README с архитектурой сетки и схемой линий"
git branch -M main
git remote add origin <URL_ВАШЕГО_РЕПОЗИТОРИЯ>
git push -u origin main
```
