# 🧨 Git — система контроля версий

![Git](https://img.shields.io/badge/Git-2.x-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/Platform-GitHub-181717?logo=github&logoColor=white)
![Status](https://img.shields.io/badge/статус-✅%20шпаргалка%20коксурса-success)

## 🎓 Зачем это репо

Этот репозиторий родился в мае 2025 на уроке знакомства с Git —
и его название обязывает: теперь здесь живёт **шпаргалка по Git**,
которая используется по всему курсу (от `init` до Pull Request).

> 📝 История репо: в мае 2025 здесь был первый коммит, позже через
> «Add files via upload» завалились файлы C++-проекта «телефонной книжки»
> и случайно закоммиченный системный конфиг Git for Windows
> (`Git/etc/gitconfig`). Дубль проекта теперь живет в
> [Console-Project](https://github.com/ZemNyux/Console-Project)
> в комплектном виде (.sln, .vcxproj), мусор вычищен —
> репо получило второй шанс.

## 📖 Базовая шпаргалка

### Первый раз в проекте

| Команда | Что делает |
|---|---|
| `git init` | создаёт репо в текущей папке |
| `git clone <url>` | скачает существующий репо |
| `git status` | что изменено, что не закоммичено |

### Каждый день

| Команда | Что делает |
|---|---|
| `git add .` / `git add <file>` | добавить изменения в индекс |
| `git commit -m "msg"` | зафиксировать снимок |
| `git push` | отправить коммиты на сервер |
| `git pull` | забрать чужие изменения |
| `git log --oneline` | история коммитов |
| `git diff` | что именно поменялось |

### Ветки

| Команда | Что делает |
|---|---|
| `git branch` | список веток |
| `git branch <name>` | создать ветку |
| `git switch <name>` | переключиться |
| `git merge <name>` | влить ветку в текущую |
| `git branch -d <name>` | удалить слитую ветку |

## ⚠️ Как НЕ надо (личный опыт этого репо)

- **Не закоммичивай файлы установки Git.** Здесь когда-то оказалась
> папка `Git/etc/gitconfig` — системный конфиг Git for Windows,
> случайно попавший в репо. Конфиги пользователя (`~/.gitconfig`)
> и установки — не часть проекта; для своего имени/почты
> используй `git config --global user.name` и `user.email`.
- **Не дублируй проекты в нескольких репо.** Тот же файл,
> залитый через веб-интерфейс в два репо, через месяц невозможно
> отличить от актуального. Один проект — один дом.
- **Не заливай файлы через «Add files via upload»**, если проект
> живёт локально с `.sln`/`.vcxproj`: аплоад теряет структуру решения.

## 🔗 Полезные ссылки

- [Официальная документация Git](https://git-scm.com/doc)
- [Git for Windows](https://gitforwindows.org/)
- [GitHub Docs](https://docs.github.com/)
- [Pro Git — книга онлайн](https://git-scm.com/book/ru/v2)

## 🔗 Другие репо курса

| Репо | Тема |
|---|---|
| [Console-Project](https://github.com/ZemNyux/Console-Project) | C++ консольные проекты |
| [OOP-C-](https://github.com/ZemNyux/OOP-C-) | ООП на C++ |
| [CSharp](https://github.com/ZemNyux/CSharp) | C# / .NET |
| [PythonWEB](https://github.com/ZemNyux/PythonWEB) | Python: Django REST Framework |
| [VSC](https://github.com/ZemNyux/VSC) | курс Visual Studio Code |
