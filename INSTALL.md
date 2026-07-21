# Установка

Репозиторий одинаково работает на Windows и macOS, в Codex и в Claude Code. Нужен только `git`
(и агент — Codex CLI или Claude Code).

## 1. Склонировать репозиторий

**Windows (PowerShell) или macOS (Terminal) — команда одинаковая:**

```bash
git clone https://github.com/StanislavKlodt/addu-audit-skills
cd addu-audit-skills
```

## 2. (для 152-ФЗ) склонировать тулкит рядом

Аудит 152-ФЗ живёт в отдельном репозитории. Если планируешь его делать:

```bash
git clone https://github.com/StanislavKlodt/addu-152fz-toolkit
```

Когда запустишь аудит с 152-ФЗ, оркестратор `run-audits` **сам спросит путь** к этой папке.

## 3. Открыть в агенте

### Codex (macOS / Windows)

Запусти Codex **из папки репозитория** (`addu-audit-skills`). Codex автоматически прочитает
`AGENTS.md` и будет знать все скиллы. Просто попроси нужный аудит:

```
сделай маркетинговый и технический аудит сайта example.ru
```

### Claude Code (macOS / Windows)

Открой папку репозитория в Claude Code. Скиллы из `.claude/skills/` подхватятся автоматически —
их видно по `/`-меню. Можно попросить аудит словами или вызвать `run-audits` напрямую.

## 4. (опционально) сканер SquirrelScan для техаудита

Сканер (~118 МБ) лежит в [Releases](https://github.com/StanislavKlodt/addu-audit-skills/releases),
не в git. Скачай бинарь под свою ОС и положи в `.claude/skills/bitrix-technical-audit/tools/`:

**Windows:**
```
tools/squirrel.exe
```

**macOS:**
```
tools/squirrel
chmod +x .claude/skills/bitrix-technical-audit/tools/squirrel
```

Без него техаудит всё равно работает (методика опирается и на другие проверки), но без данных
SquirrelScan.

## Результаты

Все отчёты пишутся в `output/{domain}/` внутри репозитория. Эта папка в `.gitignore` —
клиентские данные не попадают в git. Хочешь сохранить выдачу клиенту — забирай файлы из
`output/` вручную.

## Обновление до свежей версии

```bash
git pull
```
