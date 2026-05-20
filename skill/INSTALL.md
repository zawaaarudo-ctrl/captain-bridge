# Установка skill «deep» (Captain Bridge)

## Требования

- [Claude Code](https://docs.claude.com/en/docs/claude-code) установлен и работает.
- Локальный vault (директория с markdown-файлами под структуру `knowledge/`, `daily/`, `sprints/`, `tasks/`).

## Шаги

1. **Скопировать skill в личную папку Claude Code:**

   **macOS / Linux:**
   ```bash
   mkdir -p ~/.claude/skills/deep
   cp skill/SKILL.md ~/.claude/skills/deep/
   ```

   **Windows (PowerShell):**
   ```powershell
   New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills\deep"
   Copy-Item skill/SKILL.md "$env:USERPROFILE\.claude\skills\deep\"
   ```

2. **Адаптировать пути в `SKILL.md` под свой vault.**
   Откройте `~/.claude/skills/deep/SKILL.md` и замените упоминания `vault/` на конкретный путь вашего хранилища, например:
   - `C:/Users/your-name/obsidian-vault/`
   - `/Users/your-name/Documents/vault/`

3. **Перезапустить Claude Code** (или открыть новую сессию).

4. **Проверить, что skill виден.**
   В Claude Code наберите `/deep` — должна появиться подсказка с описанием.

## Первый запуск

```
/deep
```

Skill:
- Подтянет контекст из `vault/knowledge/vision.md`, активного спринта и последнего дневного файла.
- Спросит четыре вопроса (физика, эмоция, метафора, регулярная публикация).
- Соберёт `daily/YYYY-MM-DD.md` с шестью шагами + заготовкой вечерней рефлексии.

## Что нужно подготовить заранее

Перед первым `/deep`:

1. **Файл Видения** — `vault/knowledge/vision.md` (или другое имя). Хотя бы черновик одной арки. Шаблон: `templates/vision.md`.
2. **Активный спринт** — `vault/sprints/YYYY-MM-DD—YYYY-MM-DD.md`. Шаблон: `templates/sprint.md`.
3. **Папка `daily/`** — создать, пусть будет пустой.

Без этих трёх артефактов skill отработает, но без контекста — будет просто заготовка дневного файла.

## Прокатка задним числом

Если нужно собрать мостик за прошлую дату (например, восстановить пропущенный день):

```
/deep 2026-05-15
```

Skill использует указанную дату вместо текущей.

## Дальнейшая адаптация

Skill — отправная точка, не финальная истина. Адаптируйте под свой контекст:

- Имя ассистента (в тексте указан «Аттракцион» как пример).
- Дефолты времени (активная фаза до 23:00 и т.д.).
- Цветовая палитра под ваши категории.
- Дополнительные секции в дневном файле (например, voice-reflections, daily-кварки).

Источник истины адаптации — ваш `templates/vision.md` после первого прохода методологии.
