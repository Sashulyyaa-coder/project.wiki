# Бэклог проекта (Backlog)
 
В данном разделе описан бэклог Telegram-бота «Комплимент в ответ»: как задачи связаны со структурой декомпозиции ([WBS](WBS)), какие используются лейблы и как расставлены приоритеты. Сами задачи находятся в разделе [Issues](https://github.com/Sashulyyaa-coder/project/issues).
 
---
 
## 1. Связь задач со структурой декомпозиции
 
Каждый рабочий пакет WBS оформлен как отдельная задача. Код пакета указан в начале названия: например, задача `[1.4.1] Сервис выбора комплимента и команда /compliment` соответствует пакету 1.4.1 в [WBS](WBS). В описании задачи есть ссылка на функцию из [Requirements](Requirements), use cases и критерии приёмки.
 
Всего в бэклоге **32 задачи**.
 
---
 
## 2. Лейблы
 
Лейблы введены по трём основаниям декомпозиции и по приоритету. Каждая задача имеет один лейбл релиза, один или несколько лейблов архитектуры, один лейбл фазы и один лейбл приоритета. Название лейбла ведёт на отфильтрованный список задач.
 
### 2.1. По релизам
 
| Лейбл | Значение | Задач |
| :--- | :--- | :-: |
| [`MVP`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3AMVP) | Базовый бот (2 недели) | 16 |
| [`Release-1`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3ARelease-1) | Полная версия | 8 |
| [`Release-2`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3ARelease-2) | План развития | 5 |
| [`Later`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3ALater) | Отложено, вне текущего объёма | 3 |
 
### 2.2. По архитектуре
 
| Лейбл | Значение | Задач |
| :--- | :--- | :-: |
| [`backend`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Abackend) | Логика бота (Python, aiogram) | 23 |
| [`db`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Adb) | База данных и слой доступа к данным | 7 |
| [`integration`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Aintegration) | Интеграции: Telegram API, внешние сервисы | 5 |
| [`devops`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Adevops) | Развёртывание, мониторинг, резервное копирование | 3 |
| [`docs`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Adocs) | Документация | 1 |
 
### 2.3. По фазам жизненного цикла
 
| Лейбл | Значение | Задач |
| :--- | :--- | :-: |
| [`analysis`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Aanalysis) | Анализ | 3 |
| [`design`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Adesign) | Проектирование | 1 |
| [`implementation`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Aimplementation) | Разработка | 20 |
| [`testing`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Atesting) | Тестирование | 5 |
| [`deployment`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Adeployment) | Внедрение | 3 |
 
---
 
## 3. Приоритизация (MoSCoW)
 
Для приоритизации выбран метод MoSCoW: он прост для небольшого проекта с одним разработчиком и хорошо сочетается с релизами. Распределение выполнено по правилу: в **Must** попадает всё, без чего MVP не работает; в **Should** — важное, но обходимое; в **Could** — полезное при наличии времени; в **Won't** — то, что сознательно не делается в текущей версии.
 
| Лейбл | Значение | Задач | Что входит |
| :--- | :--- | :-: | :--- |
| [`must`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Amust) | Must have | 12 | Каркас, база данных, команды `/start`, `/help`, `/compliment`, ответы на сообщения, выбор стиля, ручная проверка MVP, развёртывание |
| [`should`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Ashould) | Should have | 9 | Управление шаблонами, автотесты, README, ежедневные напоминания, обратная связь, резервное копирование |
| [`could`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Acould) | Could have | 8 | Статистика, мониторинг, нагрузочная проверка, групповые чаты, персональные комплименты |
| [`wont`](https://github.com/Sashulyyaa-coder/project/issues?q=is%3Aissue+label%3Awont) | Won't have | 3 | Premium-подписка, LLM-генерация, часовые пояса |
 
Приоритет Must выставлен не всем задачам MVP: управление шаблонами через команды (F5) отнесено к Should, потому что на старте базу можно наполнить файлом `data/compliments.json`.
 
---
 
## 4. Полный список задач
 
| WBS | Задача | Релиз | Архитектура | Фаза | Приоритет |
| :-: | :--- | :-: | :--- | :-: | :-: |
| 1.1.1 | Структура проекта, зависимости и конфигурация | `MVP` | `backend` | `implementation` | `must` |
| 1.1.2 | Точка входа: запуск бота на aiogram и логирование | `MVP` | `backend` | `implementation` | `must` |
| 1.2.1 | Схема БД (users, compliments) и слой Repository | `MVP` | `db` | `design` | `must` |
| 1.2.2 | Начальная загрузка и наполнение compliments.json | `MVP` | `db` | `implementation` | `must` |
| 1.3.1 | Команды /start и /help | `MVP` | `backend` | `implementation` | `must` |
| 1.4.1 | Сервис выбора комплимента и команда /compliment | `MVP` | `backend` | `implementation` | `must` |
| 1.5.1 | Подбор комплимента по ключевым словам | `MVP` | `backend` | `implementation` | `must` |
| 1.5.2 | Обработчик текстовых сообщений с запасным вариантом | `MVP` | `backend` | `implementation` | `must` |
| 1.6.1 | Команда /style и сохранение стиля в профиле | `MVP` | `backend`, `db` | `implementation` | `must` |
| 1.6.2 | Учёт выбранного стиля при выдаче комплиментов | `MVP` | `backend` | `implementation` | `must` |
| 1.7.1 | Проверка прав администратора по ADMIN_IDS | `MVP` | `backend` | `implementation` | `should` |
| 1.7.2 | Команды /add_compliment и /disable_compliment | `MVP` | `backend` | `implementation` | `should` |
| 1.8.1 | Автотесты сервиса подбора и разбора команд | `MVP` | `backend` | `testing` | `should` |
| 1.8.2 | Ручная проверка use cases UC-01 – UC-09 | `MVP` | `backend` | `testing` | `must` |
| 1.8.3 | Развёртывание на VDS с автоперезапуском | `MVP` | `devops` | `deployment` | `must` |
| 1.8.4 | README: актуальная инструкция по запуску | `MVP` | `docs` | `deployment` | `should` |
| 2.1.1 | Таблица подписок и команды /subscribe, /unsubscribe | `Release-1` | `backend`, `db` | `implementation` | `should` |
| 2.1.2 | Планировщик APScheduler: ежедневная рассылка | `Release-1` | `backend`, `integration` | `implementation` | `should` |
| 2.2.1 | Команда /feedback: оценка 1–5 и комментарий | `Release-1` | `backend`, `db` | `implementation` | `should` |
| 2.2.2 | Команда /stats для администратора | `Release-1` | `backend` | `implementation` | `could` |
| 2.3.1 | Ежедневное резервное копирование БД | `Release-1` | `devops`, `db` | `implementation` | `should` |
| 2.3.2 | Внешний мониторинг доступности бота | `Release-1` | `devops`, `integration` | `deployment` | `could` |
| 2.3.3 | Нагрузочная проверка: 10 сообщений в секунду | `Release-1` | `backend` | `testing` | `could` |
| 2.4.1 | Ручная проверка UC-10 – UC-13 в клиентах Telegram | `Release-1` | `backend` | `testing` | `should` |
| 3.1.1 | Реакция бота в группе только на команды и упоминания | `Release-2` | `backend`, `integration` | `implementation` | `could` |
| 3.1.2 | Ограничение частоты: 1 комплимент в минуту на группу | `Release-2` | `backend` | `implementation` | `could` |
| 3.2.1 | Шаблоны с подстановкой {name} и поводами | `Release-2` | `db` | `implementation` | `could` |
| 3.2.2 | Команда /for с выбором повода | `Release-2` | `backend` | `implementation` | `could` |
| 3.3.1 | Ручная проверка use cases UC-14 – UC-15 | `Release-2` | `backend` | `testing` | `could` |
| 4.1.1 | Premium-подписка через Telegram Stars | `Later` | `integration` | `analysis` | `wont` |
| 4.2.1 | Генерация комплиментов через LLM API | `Later` | `integration` | `analysis` | `wont` |
| 4.2.2 | Часовые пояса пользователей для рассылки | `Later` | `backend` | `analysis` | `wont` |
 
---
 
## 5. Связанные страницы
 
* [Структурная декомпозиция (WBS)](WBS)
* [Функциональные требования (Requirements)](Requirements)
* [Все задачи (Issues)](https://github.com/Sashulyyaa-coder/project/issues)