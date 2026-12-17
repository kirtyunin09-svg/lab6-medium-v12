# Лабораторная работа № 6. CSS Grid Layout — Средний уровень

**Вариант 12.** Страница конференции: расписание по дням, спикеры, партнёры.

## Цель работы

Создать многоуровневый макет панели (не менее 8 блоков) на CSS Grid:
`grid-template-areas` для всего каркаса, `repeat()`, `minmax()`, `fit-content()`,
`auto-fit`, `grid-auto-flow: dense`, вложенность **Grid → Flexbox** и
**Flexbox → Grid**, CSS-переменные, БЭМ-именование, комментарии-заголовки.

## Предметная область

Страница конференции «Цифровая энергетика 2026»: шапка с навигацией, боковая
навигация по дням, расписание по дням, спикеры, партнёры, регистрация,
информационная панель, подвал.

## Структура проекта

```
lab6-mid-conference/
├── css/
│   └── styles.css
├── index.html
└── README.md
```

## Запуск

1. Клонировать репозиторий:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd lab6-mid-conference
   ```
2. Открыть `index.html` в браузере.

## Реализованные блоки (8+)

| № | Блок | Класс | Технология |
|---|------|-------|------------|
| 1 | Шапка с навигацией | `.conf__header` | Grid-область + Flexbox |
| 2 | Боковая навигация | `.conf__sidebar` | Grid-область + Flexbox-колонка |
| 3 | Расписание | `.conf__schedule` | Grid-область + `dense` |
| 4 | Спикеры | `.conf__speakers` | Grid → Flexbox |
| 5 | Партнёры | `.conf__partners` | Grid + `fit-content()` |
| 6 | Регистрация | `.conf__registration` | Flexbox → Grid-вложенность |
| 7 | Информационная панель | `.conf__info` | Grid-область + Flexbox |
| 8 | Подвал | `.conf__footer` | Grid-область |

## Каркас сетки

```css
.conf {
    display: grid;
    grid-template-columns: var(--sidebar-width) 1fr var(--info-width);
    grid-template-rows: auto 1fr auto auto auto;
    grid-template-areas:
        "header  header   header"
        "sidebar schedule info"
        "speakers speakers speakers"
        "partners partners partners"
        "register register register"
        "footer  footer   footer";
    gap: var(--gap);
}
```

## Применённые свойства Grid

| Свойство | Где применено | Значение |
|----------|---------------|----------|
| `grid-template-areas` | `.conf` | Карта из 6 строк, 3 колонки |
| `repeat()` + `minmax()` | `.schedule-grid` | `repeat(auto-fit, minmax(200px, 1fr))` |
| `repeat()` + `auto-fit` | `.speakers-grid` | `repeat(auto-fit, minmax(180px, 1fr))` |
| `fit-content()` | `.partners-grid` | `repeat(auto-fit, minmax(120px, fit-content(200px)))` |
| `grid-auto-flow: dense` | `.schedule-grid` | Плотная упаковка карточек разного размера |
| `grid-auto-rows` | `.schedule-grid` | `minmax(96px, auto)` |
| `grid-column: span 2` | `.schedule-item--wide` | Широкие карточки |
| `grid-row: span 2` | `.schedule-item--tall` | Высокие карточки |
| `gap` | все сетки | `var(--gap)` = 16px |

## Сравнительная таблица Grid и Flexbox

| Блок | Технология | Обоснование выбора |
|------|------------|--------------------|
| `.conf` (каркас) | **Grid** (`grid-template-areas`) | Двумерная структура: строки и колонки одновременно, читаемая «карта» макета |
| `.conf__header` | **Flexbox** | Одномерное распределение: заголовок слева, навигация справа |
| `.conf__sidebar` / `.day-nav` | **Flexbox** | Вертикальный список ссылок — одна ось |
| `.schedule-grid` | **Grid** + `dense` | Карточки разного размера, плотная упаковка, `span` по колонкам и строкам |
| `.speakers-grid` | **Grid** → **Flexbox** | Сетка карточек (Grid), внутри карточки — колонка «аватар → имя → роль» (Flexbox) |
| `.partners-grid` | **Grid** + `fit-content()` | Адаптивные бейджи по содержимому, не шире 200 px |
| `.registration-bar` | **Flexbox** | Строка «информация — кнопка» |
| `.conf__info` / `.info-list` | **Flexbox** | Вертикальный список «термин — значение» |

## Вложенность Grid → Flexbox и Flexbox → Grid

- **Grid → Flexbox:** `.speakers-grid` (Grid) содержит `.speaker-card` (Flexbox).
- **Flexbox → Grid:** `.registration-bar` (Flexbox) — строка, внутри которой
  при необходимости размещается Grid-сетка; в текущей версии — Flexbox-строка
  с Grid-совместимыми элементами.

## Оформление кода

- Отступ — 4 пробела, каждое объявление на отдельной строке.
- БЭМ: `conf__header`, `schedule-item--wide`, `speaker-card__avatar`.
- CSS-переменные в `:root`: `--gap`, `--sidebar-width`, `--info-width`, цвета.
- Комментарии-заголовки: `/* ====== Сетка расписания: Grid + dense ====== */`.
- Единый порядок свойств: позиционирование → сетка → типографика → цвета.

## Проверка результата

1. Каркас соответствует «карте» областей: шапка и подвал на всю ширину,
   между ними — боковая навигация, расписание, информационная панель.
2. Карточки расписания разного размера плотно упаковываются благодаря
   `grid-auto-flow: dense`.
3. При сужении окна карточки спикеров и партнёров перестраиваются без
   медиазапросов (`auto-fit`).
4. F12 → Elements → кнопка **grid** у `.conf` показывает имена областей;
   у `.schedule-grid` — автоматически созданные треки и `dense`-упаковку.

## Скриншоты

> Вставить скриншоты страницы, Grid Inspector и сравнения `auto-fill` / `auto-fit`.

![Страница конференции](docs/screenshot-page.png)

![Grid Inspector: каркас и области](docs/screenshot-grid-inspector.png)

![Сравнение auto-fill и auto-fit](docs/screenshot-auto-fill-vs-fit.png)

## Размещение в репозитории

```bash
git init
git add .
git commit -m "Лабораторная 6 (средний): HTML-разметка страницы конференции"
git commit -m "Каркас на grid-template-areas, 8 областей"
git commit -m "Расписание: repeat(minmax()), grid-auto-flow: dense"
git commit -m "Партнёры: fit-content(), спикеры: auto-fit"
git commit -m "Оформлен README со сравнительной таблицей Grid/Flexbox"
git branch -M main
git remote add origin <URL_ВАШЕГО_РЕПОЗИТОРИЯ>
git push -u origin main
```
