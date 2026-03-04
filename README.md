# /visual_map skill for OpenClaw

Готовый skill `visual_map` для генерации self-contained HTML-диаграмм и визуальных карт.

## Установка (самый простой способ)

```bash
mkdir -p ~/workspace/skills
git clone https://github.com/ayboshai/visual_map-skill.git /tmp/visual_map-skill
cp -R /tmp/visual_map-skill/visual_map ~/workspace/skills/visual_map
```

После этого открой новую сессию OpenClaw (или перезапусти Gateway), и команда `/visual_map` будет доступна.

## Установка из архива

В репозитории есть `visual_map.skill` (zip-архив skill-папки). Можно скачать и распаковать в `~/workspace/skills/visual_map`.

## Что внутри

- `visual_map/SKILL.md`
- `visual_map/prompts/*`
- `visual_map/references/*`
- `visual_map/templates/*`
- `visual_map/banner.png`
