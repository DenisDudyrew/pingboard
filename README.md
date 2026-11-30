# Пингборд

[![Проверки и сборка](https://github.com/DenisDudyrew/pingboard/actions/workflows/desktop.yml/badge.svg?branch=main)](https://github.com/DenisDudyrew/pingboard/actions/workflows/desktop.yml)

Пингборд — настольная доска со стикерами для рабочих задач и личных планов. Задачи и настройки хранятся локально в SQLite. Для работы с доской не нужен аккаунт.

## Скачать и установить

1. Откройте [GitHub Releases](https://github.com/DenisDudyrew/pingboard/releases) и скачайте файл `Pingboard-<версия>-macOS-Apple-Silicon.dmg` из раздела Assets.
2. Откройте DMG и перетащите Pingboard в «Программы».
3. Запустите Pingboard из Finder. При настройке первого напоминания разрешите уведомления macOS.

Установщик предназначен для Mac с Apple Silicon.

## Что умеет Пингборд

- Свободная доска заполняет окно под компактной шапкой. Палитра находится слева, масштаб и «В начало» — справа внизу, выбор фона — слева внизу. Поиск и фильтры открываются по кнопке с лупой. Перетащите цвет из палитры на доску или в колонку канбана, затем дважды щёлкните по стикеру или нажмите правой кнопкой. Над углом стикера по дуге появятся квадратные кнопки редактирования, завершения и уничтожения. На доске карандаш включает редактирование прямо в стикере. «Детали» открывают полный редактор с настройками, включая цвет пина. Крестик и галочка находятся сверху.
- Области группируют стикеры на свободной доске. Перетащите кнопку области из левой палитры на полотно или нажмите её, чтобы поставить область в центре. Новые области и стикеры получают название «Поменяй меня». Перетяните край или угол области, чтобы изменить размер. Дважды щёлкните по области, чтобы открыть меню редактирования и удаления. Перетаскивание области переносит стикеры, центр которых находится внутри неё. В пересечении областей стикер относится к верхней. При удалении области стикеры остаются на доске.
- Два пальца на трекпаде перемещают полотно, щипок меняет масштаб. Выберите результат поиска, чтобы перейти к стикеру.
- В меню «Данные» можно сохранить JSON-копию задач и настроек или восстановиться из неё. На Mac обе копии, включая копию перед восстановлением, сохраняются в «Загрузки».
- Пять фонов для свободной доски: сетка, облако, графит, линии и мята.
- Карточки с заметками, цветными метками и чек-листами.
- Отдельный канбан с перетаскиванием между колонками «В планах», «В работе» и «Готово».
- Поиск по названию, заметке и меткам, фильтры «Работа» и «Личное».
- Экран «Сегодня» с просроченными задачами, сроками на сегодня и ближайшей будущей задачей.
- Системные напоминания macOS по срокам задач. При переносе срока приложение обновляет напоминание, при завершении или удалении отменяет его.

- Действие «Уничтожить» удаляет стикер с одним из семи случайных эффектов: огонь, пробоины, электрический разряд, ветер, разрез, пиксели или складывание. Эффекты длятся 1,55–1,8 секунды. Два одинаковых эффекта подряд не выпадают. Системная настройка уменьшения движения отключает анимацию.

## Горячие клавиши на доске

| Клавиши | Действие |
| --- | --- |
| ⌘⇧N | Создать стикер |
| ⌘⇧A | Создать область |
| ⌘F | Открыть поиск |
| ⌘+ / ⌘− | Изменить масштаб |
| ⌘0 | Вернуть полотно в начало и масштаб 100% |
| Стрелки | Сдвинуть стикер или область в фокусе |
| Enter / Esc | Открыть действие в фокусе или закрыть редактор |

Список также доступен по кнопке клавиатуры на доске.

## Что нового

[Документация проекта](docs/project.md) · [История обновлений](CHANGELOG.md) · [Релизы на GitHub](https://github.com/DenisDudyrew/pingboard/releases)

## Архитектура

### Общее описание

Пингборд — локальное (local-first) настольное приложение: все данные остаются на устройстве, серверной части нет. Единственная внешняя интеграция — системные уведомления macOS. Приложение также запускается в браузере: без настольного слоя данные хранятся в `localStorage`, а напоминания работают через Notification API, пока открыта вкладка.

Система состоит из четырёх слоёв:

| Слой | Технологии | Ответственность |
| --- | --- | --- |
| Интерфейс | React 19, TypeScript, Vite | Состояние задач и настроек, доска, канбан, экран «Сегодня», редактор, эффекты |
| Настольный слой | Tauri 2, Rust (`src-tauri/src/main.rs`) | Окно приложения и команды доступа к данным |
| Хранилище | SQLite (`pingboard.sqlite`) | Задачи, настройки и очередь изменений напоминаний |
| Уведомления | Swift (`src-tauri/Reminder.swift`) | Планирование и отмена системных уведомлений macOS через FFI |

Интерфейс общается с настольным слоем только через команды Tauri. Все сохранения проходят единую очередь `taskQueue` в `app.tsx`, поэтому операции не гонятся друг с другом. Задачи и настройки хранятся в SQLite как JSON-документы (таблицы `board` и `settings`), а таблица `pending_reminders` держит очередь изменений напоминаний, переживающую перезапуск приложения.

Модель задачи: `id`, `title`, `note`, `due` (срок), `area` («Работа» или «Личное»), `stage` (0 — «В планах», 1 — «В работе», 2 — «Готово»), цвета `paper` и `pinColor`, `position` на доске, `tags`, чек-лист `steps` и служебный флаг `pinged`.

### Диаграмма компонентов

```mermaid
flowchart LR
  subgraph ui["Интерфейс — React + TypeScript + Vite"]
    app["app.tsx — состояние, очередь сохранений, редактор"]
    board["sticky-board.tsx — полотно, палитра, масштаб"]
    view["board-view.ts — поиск, фильтры, колонки"]
    zones["board-zones.ts — области"]
    fx["sticker-effects.ts — эффекты"]
    rem["reminders.ts — расчёт изменений напоминаний"]
    bak["backup.ts — валидация JSON-копий"]
  end
  subgraph native["Настольный слой — Tauri + Rust"]
    rs["main.rs — команды Tauri"]
    swift["Reminder.swift — планирование уведомлений"]
  end
  db[("SQLite: board · settings · pending_reminders")]
  os["macOS UserNotifications"]
  ls[("localStorage — браузерная версия")]

  app --> board
  app --> view
  app --> zones
  app --> fx
  app --> rem
  app --> bak
  app -- "invoke" --> rs
  rs --> db
  rs --> swift
  swift --> os
  app -. "без Tauri" .-> ls
```

### Команды Tauri

| Команда | Назначение |
| --- | --- |
| `load_tasks` | Прочитать задачи из таблицы `board` |
| `save_tasks` | В одной транзакции записать задачи, настройки и изменения напоминаний |
| `load_settings` / `save_settings` | Прочитать или записать настройки (вид, фильтр, фон, камера, области) |
| `reminder` | Передать напоминание в Swift; `epoch = 0` снимает уведомление |
| `load_pending_reminders` | Прочитать очередь изменений напоминаний |
| `ack_reminder` | Удалить подтверждённое изменение из очереди |
| `write_backup` | Сохранить JSON-копию в «Загрузки» под уникальным именем |

### Жизненный цикл задачи

```mermaid
stateDiagram-v2
  state "В планах" as planned
  state "В работе" as active
  state "Готово" as done
  [*] --> planned : создание стикера
  planned --> active : канбан или статус в редакторе
  active --> planned : канбан или статус в редакторе
  planned --> done : канбан или статус в редакторе
  active --> done : «Готово», канбан или статус
  done --> active : вернуть в работу
  planned --> [*] : уничтожение
  active --> [*] : уничтожение
  done --> [*] : уничтожение
  note right of done : переход в «Готово» отменяет напоминание
```

### Сценарий: запуск приложения

```mermaid
sequenceDiagram
  actor User as Пользователь
  participant UI as "Интерфейс (app.tsx)"
  participant RS as "main.rs (Tauri)"
  participant DB as "SQLite"
  participant SW as "Reminder.swift"
  participant OS as "macOS UserNotifications"

  User->>UI: Запуск приложения
  UI->>RS: load_settings
  RS->>DB: SELECT настройки
  RS-->>UI: вид, фильтр, фон, камера, области
  UI->>RS: load_tasks
  RS->>DB: SELECT задачи
  RS-->>UI: список задач
  UI->>RS: load_pending_reminders
  RS->>DB: SELECT из pending_reminders
  RS-->>UI: очередь напоминаний
  loop Каждое напоминание из очереди
    UI->>RS: reminder(id, title, epoch)
    RS->>SW: pingboard_reminder (FFI)
    SW->>OS: запланировать или отменить UNNotificationRequest
    SW-->>RS: статус
    RS-->>UI: ok или ошибка разрешения
    UI->>RS: ack_reminder(id, payload)
    RS->>DB: DELETE из pending_reminders
  end
```

### Сценарий: создание задачи с напоминанием

```mermaid
sequenceDiagram
  actor User as Пользователь
  participant UI as "Интерфейс (app.tsx)"
  participant REM as "reminders.ts"
  participant RS as "main.rs (Tauri)"
  participant DB as "SQLite"
  participant SW as "Reminder.swift"
  participant OS as "macOS UserNotifications"

  User->>UI: Создать стикер и задать срок
  UI->>UI: save(): единая очередь операций
  UI->>REM: reminderChanges(было, стало)
  REM-->>UI: изменения (epoch срока или 0 для снятия)
  UI->>RS: save_tasks(data, reminders, settings)
  RS->>DB: транзакция: задачи + настройки + pending_reminders
  RS-->>UI: ok
  UI->>RS: reminder(id, title, epoch)
  RS->>SW: pingboard_reminder (FFI)
  alt Срок в будущем
    SW->>OS: requestAuthorization, затем add UNNotificationRequest
  else epoch = 0 (снятие напоминания)
    SW->>OS: removePendingNotificationRequests
  end
  SW-->>RS: статус
  RS-->>UI: ok или «Проверь разрешение на уведомления»
  UI->>RS: ack_reminder
  RS->>DB: DELETE из pending_reminders
```

Перенос срока, завершение и удаление задачи идут по той же цепочке: `reminderChanges` вычисляет разницу, а `epoch = 0` отменяет системное уведомление.

### Сценарий: уничтожение стикера и возврат

```mermaid
sequenceDiagram
  actor User as Пользователь
  participant UI as "Интерфейс (app.tsx)"
  participant FX as "sticker-effects.ts"
  participant RS as "main.rs (Tauri)"
  participant DB as "SQLite"

  User->>UI: «Уничтожить» стикер
  UI->>RS: save_tasks (задача удалена)
  RS->>DB: транзакция
  RS-->>UI: ok
  UI->>FX: destroySticker(рамка, цвет, заголовок)
  FX-->>User: один из 7 эффектов, 1,55–1,8 с
  UI-->>User: тост «Удалено · Вернуть» на 8 секунд
  alt «Вернуть» в течение 8 секунд
    User->>UI: Вернуть
    UI->>RS: save_tasks (задача восстановлена на прежнюю позицию)
    RS->>DB: транзакция
    RS-->>UI: ok
    UI->>FX: отмена эффекта (убрать «призрак» стикера)
  else 8 секунд прошло
    UI->>UI: тост скрывается, возврат недоступен
  end
```

### Сценарий: резервная копия и восстановление

```mermaid
sequenceDiagram
  actor User as Пользователь
  participant UI as "Интерфейс (app.tsx)"
  participant BAK as "backup.ts"
  participant RS as "main.rs (Tauri)"
  participant FS as "Папка «Загрузки»"
  participant DB as "SQLite"

  alt Сохранить копию
    User->>UI: Данные → «Сохранить копию»
    UI->>RS: write_backup(JSON: задачи и настройки)
    RS->>FS: Pingboard-<метка времени>.json
    RS-->>UI: путь к файлу
  else Восстановить из копии
    User->>UI: Данные → «Восстановить из копии», выбор файла
    UI->>BAK: readBackup(файл)
    BAK-->>UI: проверенные задачи и настройки
    UI->>User: подтверждение замены
    User->>UI: подтверждает
    UI->>RS: write_backup(текущие данные)
    RS->>FS: копия на случай отката
    UI->>RS: save_tasks(данные из копии)
    RS->>DB: транзакция
    RS-->>UI: ok
  end
```

## Разработка

Интерфейс использует React, TypeScript и Vite. Настольное окно и доступ к SQLite реализованы на Tauri и Rust, напоминания — на Swift.

На Mac понадобятся Node.js 24, Rust с Cargo и инструменты командной строки Xcode.

```sh
npm ci
cargo install tauri-cli --version '^2' --locked
npm start
```

| Команда | Назначение |
| --- | --- |
| `npm test` | Собрать интерфейс и проверить логику доски, напоминаний и SQLite |
| `npm run test:ui` | Запустить браузерный тест интерфейса после `npx playwright-core install chromium` |
| `npm run test:macos` | Проверить системные напоминания в тестовом приложении с разрешёнными уведомлениями |
| `npm run build` | Собрать приложение и DMG в `src-tauri/target/release/bundle/` |

## CI/CD и выпуск версий

[GitHub Actions](https://github.com/DenisDudyrew/pingboard/actions) запускает тесты и собирает DMG для pull request и изменений в `main`. Для выпуска обновите версию в `package.json`, `package-lock.json`, `src-tauri/Cargo.toml` и `src-tauri/tauri.conf.json`. После успешной сборки из `main` GitHub публикует новую версию с установщиком и `SHA256SUMS.txt`. Повторная сборка версии доступна в артефактах Actions.
