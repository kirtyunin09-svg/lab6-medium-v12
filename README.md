# Лабораторная работа № 6. CSS Grid Layout — Средний уровень

**Вариант 12.** Страница вакансии: описание, требования, процесс отбора.

## Цель работы

Создать многоуровневый макет панели (не менее 8 блоков) на CSS Grid:
`grid-template-areas` для всего каркаса, `repeat()`, `minmax()`, `fit-content()`,
`auto-fit`, `grid-auto-flow: dense`, вложенность **Grid → Flexbox** и
**Flexbox → Grid**, CSS-переменные, БЭМ-именование, комментарии-заголовки.

## Предметная область

Страница вакансии «Инженер АСУ ТП»: шапка с навигацией, боковая навигация по
разделам, описание вакансии, требования, условия, процесс отбора, форма
отклика, информационная панель, подвал.

## Структура проекта

```
lab6-mid-vacancy/
├── css/
│   └── styles.css
├── index.html
└── README.md
```

## Запуск

1. Клонировать репозиторий:
   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd lab6-mid-vacancy
   ```
2. Открыть `index.html` в браузере (Яндекс Браузер / Google Chrome).

## Реализованные блоки (9)

| № | Блок | Класс | Технология |
|---|------|-------|------------|
| 1 | Шапка с навигацией | `.vacancy__header` | Grid-область + Flexbox |
| 2 | Боковая навигация | `.vacancy__sidebar` | Grid-область + Flexbox-колонка |
| 3 | Описание вакансии | `.vacancy__about` | Grid-область + `dense` |
| 4 | Требования | `.vacancy__requirements` | Grid → Flexbox |
| 5 | Условия | `.vacancy__conditions` | Grid + `fit-content()` |
| 6 | Процесс отбора | `.vacancy__process` | Grid-область + Flexbox-колонка |
| 7 | Форма отклика | `.vacancy__apply` | Flexbox-строка |
| 8 | Информационная панель | `.vacancy__info` | Grid-область + Flexbox |
| 9 | Подвал | `.vacancy__footer` | Grid-область |

## Каркас сетки

```css
.vacancy {
    display: grid;
    grid-template-columns: var(--sidebar-width) 1fr var(--info-width);
    grid-template-rows: auto 1fr auto auto auto auto;
    grid-template-areas:
        "header    header      header"
        "sidebar   about       info"
        "requirements requirements requirements"
        "conditions conditions conditions"
        "process   process     process"
        "apply     apply       apply"
        "footer    footer      footer";
    gap: var(--gap);
}
```

## Применённые свойства Grid

| Свойство | Где применено | Значение |
|----------|---------------|----------|
| `grid-template-areas` | `.vacancy` | Карта из 7 строк, 3 колонки, 9 областей |
| `repeat()` + `minmax()` | `.about-grid` | `repeat(auto-fit, minmax(200px, 1fr))` |
| `repeat()` + `auto-fit` | `.requirements-grid` | `repeat(auto-fit, minmax(180px, 1fr))` |
| `fit-content()` | `.conditions-grid` | `repeat(auto-fit, minmax(120px, fit-content(200px)))` |
| `grid-auto-flow: dense` | `.about-grid` | Плотная упаковка карточек разного размера |
| `grid-auto-rows` | `.about-grid` | `minmax(96px, auto)` |
| `grid-column: span 2` | `.about-item--wide` | Широкие карточки |
| `grid-row: span 2` | `.about-item--tall` | Высокие карточки |
| `gap` | все сетки | `var(--gap)` = 16px |

## Сравнительная таблица Grid и Flexbox

| Блок | Технология | Обоснование выбора |
|------|------------|--------------------|
| `.vacancy` (каркас) | **Grid** (`grid-template-areas`) | Двумерная структура: строки и колонки одновременно, читаемая «карта» макета |
| `.vacancy__header` | **Flexbox** | Одномерное распределение: заголовок слева, навигация справа |
| `.vacancy__sidebar` / `.section-nav` | **Flexbox** | Вертикальный список ссылок — одна ось |
| `.about-grid` | **Grid** + `dense` | Карточки разного размера, плотная упаковка, `span` по колонкам и строкам |
| `.requirements-grid` | **Grid** → **Flexbox** | Сетка карточек (Grid), внутри карточки — колонка «иконка → имя → описание» (Flexbox) |
| `.conditions-grid` | **Grid** + `fit-content()` | Адаптивные бейджи по содержимому, не шире 200 px |
| `.process-list` | **Flexbox** | Вертикальный список этапов — одна ось |
| `.apply-bar` | **Flexbox** | Строка «информация — кнопка» |
| `.vacancy__info` / `.info-list` | **Flexbox** | Вертикальный список «термин — значение» |

## Вложенность Grid → Flexbox и Flexbox → Grid

- **Grid → Flexbox:** `.requirements-grid` (Grid) содержит `.req-card` (Flexbox).
- **Flexbox → Grid:** `.apply-bar` (Flexbox) — строка, внутри которой
  размещаются Grid-совместимые элементы.

## Оформление кода

- Отступ — 4 пробела, каждое объявление на отдельной строке.
- БЭМ: `vacancy__header`, `about-item--wide`, `req-card__icon`.
- CSS-переменные в `:root`: `--gap`, `--sidebar-width`, `--info-width`, цвета.
- Комментарии-заголовки: `/* ====== Сетка описания: Grid + dense ====== */`.
- Единый порядок свойств: позиционирование → сетка → типографика → цвета.

## Проверка результата

1. Каркас соответствует «карте» областей: шапка и подвал на всю ширину,
   между ними — боковая навигация, описание, информационная панель.
2. Карточки описания разного размера плотно упаковываются благодаря
   `grid-auto-flow: dense`.
3. При сужении окна карточки требований и бейджи условий перестраиваются без
   медиазапросов (`auto-fit`).
4. F12 → Elements → кнопка **grid** у `.vacancy` показывает имена областей;
   у `.about-grid` — автоматически созданные треки и `dense`-упаковку.
5. Временно замените `auto-fit` на `auto-fill` в `.requirements-grid` —
   при малом числе карточек справа останутся пустые треки; верните `auto-fit`.

## Скриншоты

> Вставить скриншоты страницы, Grid Inspector и сравнения `auto-fill` / `auto-fit`.

![Страница вакансии](docs/screenshot-page.png)

![Grid Inspector: каркас и области](docs/screenshot-grid-inspector.png)

![Сравнение auto-fill и auto-fit](docs/screenshot-auto-fill-vs-fit.png)

## Размещение в репозитории

```bash
git init
git add .
git commit -m "Лабораторная 6 (средний): HTML-разметка страницы вакансии"
git commit -m "Каркас на grid-template-areas, 9 областей"
git commit -m "Описание: repeat(minmax()), grid-auto-flow: dense"
git commit -m "Условия: fit-content(), требования: auto-fit"
git commit -m "Оформлен README со сравнительной таблицей Grid/Flexbox"
git branch -M main
git remote add origin <URL_ВАШЕГО_РЕПОЗИТОРИЯ>
git push -u origin main
```
