# Obsidian Git — настройки

**Плагин:** Git by Vinzent03  
**Версия:** 2.44.0  
**Назначение:** ручная синхронизация Vault с GitHub. Автоматические Pull, Push и Commit по расписанию не используются.

## Как мы работаем

- **Pull** — получить изменения с GitHub.
- **Commit all changes and sync** — подготовить изменения, создать коммит, получить изменения с GitHub и отправить результат обратно.
- Автоматическая синхронизация по таймеру отключена.

## Automatic

**Решение: оставляем все поля по умолчанию. Ничего менять не нужно.**

Интервалы автоматических операций по умолчанию равны 0, а автоматический запуск после редактирования выключен. Поэтому Git не будет самостоятельно создавать коммиты, выполнять Pull или Push. Синхронизация происходит только по нашим командам.

Фильтры **Auto commit-and-sync glob mode** и **Globs for auto commit-and-sync** нужны только для отбора файлов при автоматических коммитах. Сейчас они нам не нужны.

## Commit

**Решение: оставляем все поля по умолчанию. Ничего менять не нужно.**

- **Stage all changes when nothing is staged** — включено по умолчанию. При обычном Commit автоматически добавляет все изменения в Stage, если там ещё ничего нет. На команду **Commit all changes and sync** эта настройка не влияет.
- **Commit message on manual commit** — стандартный шаблон: vault backup: {{date}}. Плагин подставляет дату и время.
- **Commit message script** — оставляем пустым: отдельный shell-скрипт для формирования сообщения не нужен.
- **{{date}} placeholder format** — стандартный формат: YYYY-MM-DD HH:mm:ss.
- **{{hostname}} placeholder replacement** — оставляем пустым. На компьютере используется системное имя устройства, если этот placeholder применяется в сообщении.
- **Preview commit message** — кнопка предварительного просмотра уже сформированного сообщения.
- **List filenames affected by commit in the commit body** — выключено по умолчанию. Не добавляем перечень файлов в тело каждого коммита.

## Sync

**Решение: оставляем все поля по умолчанию. Ничего менять не нужно.**

### Pull

- **Merge strategy — Merge**. При получении изменений Git объединяет удалённую историю с локальной.
- **Merge strategy on conflicts — None (Git default)**. Если один файл изменён и локально, и на GitHub, Git не выбирает версию автоматически. Конфликт разрешаем вручную.
- **Pull on startup — OFF**. При запуске Obsidian изменения с GitHub автоматически не загружаются.
- **Auto-stash changes when rebasing** относится к режиму Rebase. Мы используем Merge, поэтому этот параметр не требуется менять.

### Commit-and-sync

- **Push on commit-and-sync — ON**. После создания коммита отправляет его на GitHub.
- **Pull on commit-and-sync — ON**. Перед отправкой получает изменения с GitHub.
- **Squash commits before push — OFF**. Не объединяет несколько локальных коммитов в один перед отправкой.

Кнопка **Commit all changes and sync** выполняет полный ручной цикл: Stage → Commit → Pull → Push.

## Editor

**Решение: оставляем все поля по умолчанию. Ничего менять не нужно.**

- **Show merge conflict resolution — Both editing modes**. Показывает подсветку конфликтов и средства их разрешения в обоих режимах редактора.
- **Signs — OFF** и **Hunk commands — OFF**. Не включаем дополнительные маркеры и команды для отправки или сброса отдельных фрагментов файла.
- **Show line changes in the status bar — Disabled**. Статистика изменений строк в строке состояния не нужна.
- **Line author information — OFF**. Не показываем автора, дату и возраст каждой строки.

## Views

**Меняем только один параметр: Show date → ON. Остальное оставляем по умолчанию.**

### Source control view

- **Automatically refresh source control view on file changes — ON**. Git-панель обновляется после изменения файлов.
- **Source control view refresh interval — 7000 ms**. Задержка перед обновлением — 7 секунд.

Оба значения стандартные. Они позволяют панели обновляться автоматически, не реагируя на каждое изменение мгновенно.

### Diff view

- **Diff view style — Split**. Показывает сравнение двух версий рядом.
- **Split diff computation time limit — 50 ms**. Стандартный лимит расчёта подробного сравнения.

Оставляем оба значения по умолчанию.

### History view

- **Show author — Hide**. Имя автора в истории не показывается.
- **Show date — ON**. Включаем отображение даты коммита. Это единственное изменение в разделе Views: так проще видеть, когда создавались сохранённые версии.

## Interface

**Меняем только один параметр: Show the count of modified files in the status bar → ON. Остальное оставляем по умолчанию.**

- **Show informational notifications — ON**. Показывает уведомления об успешных операциях Git.
- **Show error notifications — ON**. Показывает уведомления об ошибках.
- **Show notifications when nothing changed — ON**. Сообщает, если Commit или Push не обнаружил изменений.
- **Show status bar — ON**. Показывает состояние Git в строке состояния Obsidian.
- **File menu integration — ON**. Добавляет команды Stage, Unstage и Add to .gitignore в контекстное меню файла.
- **Show branch status bar — ON**. Показывает текущую Git-ветку.
- **Show the count of modified files in the status bar — ON**. Включаем счётчик изменённых файлов, чтобы сразу видеть, остались ли изменения, которые ещё не отправлены.

Все перечисленные настройки, кроме последней, оставляем в стандартных значениях.

## Identity

**Решение: оставляем поля пустыми. Ничего менять не нужно.**

- **Repository author name** — локальное имя автора коммитов для этого репозитория.
- **Repository author email** — локальная почта автора коммитов для этого репозитория.

Если эти поля пустые, Git использует глобальные user.name и user.email, если они настроены. Коммиты уже отображаются на GitHub от правильного имени, поэтому задавать локальные значения повторно не нужно.

**Username on your Git server** и **Git server password or access token** относятся к мобильной версии плагина. На настольном компьютере их настраивать не требуется.

## Advanced

**Решение: оставляем все поля по умолчанию. Ничего менять не нужно.**

- **Update submodules — OFF** и **Submodule recurse checkout/switch — OFF**. Вложенные Git-репозитории в нашем Vault не используются.
- **Limit file operations to the vault — OFF**. Корень Vault совпадает с корнем Git-репозитория, поэтому дополнительное ограничение не требуется.
- **Git inactivity timeout — 120 seconds**. Git-команда прерывается, если в течение 120 секунд от неё нет вывода.
- **Custom Git binary path**, **Additional environment variables** и **Additional PATH environment variable paths** оставляем пустыми: используется обычный системный Git, дополнительные переменные и пути не нужны.
- **Repository folder within the vault** оставляем пустым, поскольку репозиторий находится в корне Vault.
- **Custom Git directory path** оставляем пустым: используется стандартный каталог .git.
- **Disable on this device — OFF**. Плагин должен оставаться включённым на этом устройстве. Эта настройка отключает сам плагин локально, а не Git в репозитории. На Arch её также оставляем выключенной.

**Debugging → Copy debug information** используем только при диагностике. Скопированные данные могут содержать чувствительные настройки, поэтому перед отправкой их нужно проверять.

## Настройки Obsidian для разных устройств

Файлы настроек Obsidian исключены из Git правилом в корневом файле .gitignore:

    .obsidian*

Поэтому каталоги .obsidian-arch, .obsidian-windows и обычный .obsidian не должны попадать в коммиты. Это правило не отключает Git-плагин: **Disable on this device** остаётся выключенным на устройствах, где мы используем Git.

## Источники

- [Git — исходный код настроек](https://github.com/Vinzent03/obsidian-git/blob/master/src/setting/settings.ts)
- [Git — значения настроек по умолчанию](https://github.com/Vinzent03/obsidian-git/blob/master/src/constants.ts)
- [Git — история изменений](https://github.com/Vinzent03/obsidian-git/blob/master/CHANGELOG.md)
- [Git — версия 2.44.0](https://github.com/Vinzent03/obsidian-git/releases/tag/2.44.0)
