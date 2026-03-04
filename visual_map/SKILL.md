---
name: visual_map
description: Generate beautiful, self-contained HTML pages that visually explain systems, code changes, plans, and data. Use when the user asks for a diagram, architecture overview, diff review, plan review, project recap, comparison table, or any visual explanation of technical concepts. Also use proactively when you are about to render a complex ASCII table (4+ rows or 3+ columns) — present it as a styled HTML page instead.
license: MIT
metadata:
  author: nicobailon
  version: "0.1.1"
  note: "Installed as /visual_map"
---

# Visual Explainer

## Goal
Генерировать self-contained HTML-страницы для наглядного объяснения архитектур, планов, диффов и табличных сравнений.

## Hard Rules
- Не использовать ASCII-арт, когда этот skill активен.
- Таблицы `4+ rows` или `3+ columns` всегда выводить в HTML (проактивно).
- HTML должен быть автономным (inline CSS/JS, без локальных ассетов).
- После генерации сообщать путь до файла.

## Workflow
1. Определить тип визуализации: architecture, flowchart, sequence, table, dashboard.
2. Выбрать шаблон:
   - `templates/architecture.html`
   - `templates/mermaid-flowchart.html`
   - `templates/data-table.html`
3. Для больших/сложных схем использовать Mermaid + themeVariables.
4. Для табличных данных использовать semantic `<table>`.
5. Применить стиль через CSS variables (целенаправленно, не default-палитра).
6. Проверить responsive и отсутствие overflow.

## Rendering Guidance
- Architecture (text-heavy): CSS grid + cards.
- Topology/flow/state/sequence: Mermaid.
- Data tables/audits/comparisons: HTML table with sticky header.
- KPI/dashboard: grid + optional chart libs из `references/libraries.md`.

## Output Location
Сохранять в:
- `~/.agent/diagrams/<descriptive-name>.html`

Открытие:
- macOS: `open ~/.agent/diagrams/<file>.html`
- Linux: `xdg-open ~/.agent/diagrams/<file>.html`

## Quality Gate
- Ясная визуальная иерархия.
- Нет обрезания текста/контейнеров.
- Поддержка light/dark mode.
- Mermaid-блоки читаемы; для больших схем есть zoom/pan.
- Структура реально отражает запрос пользователя, без шаблонной "воды".

## References
- `references/css-patterns.md` — layout, overflow, zoom controls.
- `references/libraries.md` — Mermaid/Chart.js/anime.js usage.
- `references/responsive-nav.md` — навигация для длинных страниц.
- `prompts/*.md` — готовые сценарии (diff-review, plan-review, fact-check, project-recap).
