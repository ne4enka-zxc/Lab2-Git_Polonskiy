# Лабораторная работа №2. Работа с GitFlic и расширениями Git в Visual Studio Code
**ФИО:** Полонский Иван Васильевич
**Группа:** ИСП-241
**Дата:** 04.12.2026

## Что сделано
- Проверена установка Git и настроены имя пользователя и почта.
- Создана структура проекта `Lab2_ISRPO_Полонский/backend`, выполнена инициализация репозитория с веткой `main`.
- Создано консольное приложение .NET командой `dotnet new console -o Program --use-program-main`.
- Добавлен файл `.gitignore` с папками `bin/`, `obj/`, `.vs/`.
- Выполнены коммиты через терминал и через панель Source Control в VS Code.
- Освоены команды `git log`, `git log --oneline`, `git show`, работа с ветками (`git branch`, `git switch`, `git checkout -b`) и слияние через запрос на слияние.

## Основные команды
```bash
git init -b main
git add .
git commit -m "Initial commit: create console app"
git remote add origin <ссылка_на_репозиторий>
git push -u origin main
git switch -c feature
git push --set-upstream origin feature
```

## Структура
- **backend** — корень репозитория
  - **Program** — консольный проект
    - **Program.cs** — код программы
    - **Program.csproj** — файл проекта
  - **.gitignore** — исключения для Git
