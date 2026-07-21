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

## 4. Сканер SquirrelScan для техаудита

Техаудит использует официальный CLI [SquirrelScan](https://squirrelscan.com/download). Ставится
один раз, дальше команда `squirrel` доступна из любой папки. Аккаунт для локального аудита
не нужен.

### macOS и Linux

```bash
curl -fsSL https://install.squirrelscan.com | bash
```

### Windows

Скрипта-установщика под Windows нет — скачай exe со страницы релизов и положи в папку из `PATH`
(или запускай по полному пути):

1. Открой https://github.com/squirrelscan/squirrelscan/releases/latest
2. Скачай `squirrel-<версия>-windows-x64.exe`
3. Переименуй в `squirrel.exe` и положи, например, в `C:\Windows\System32\` (или любую папку из `PATH`).

### Проверка

```bash
squirrel self version      # покажет версию
squirrel audit example.com # пробный аудит
```

Отчёт в файл: `squirrel audit example.com -f json -o report.json` (`-m N` — ограничить число
страниц). Без сканера техаудит всё равно работает (методика опирается и на другие проверки),
но без данных SquirrelScan.

## Результаты

Все отчёты пишутся в `output/{domain}/` внутри репозитория. Эта папка в `.gitignore` —
клиентские данные не попадают в git. Хочешь сохранить выдачу клиенту — забирай файлы из
`output/` вручную.

## Обновление до свежей версии

```bash
git pull
```
