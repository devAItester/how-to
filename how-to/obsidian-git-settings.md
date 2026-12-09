# Obsidian Git — настройки

**Плагин:** Git by Vinzent03  
**Версия, по которой записана конфигурация:** 2.44.0  
**Назначение:** ручная синхронизация Vault с GitHub. Автоматические Pull, Push и Commit по расписанию не используются.

## Как мы работаем

- **Pull** — получить изменения с GitHub.
- **Commit all changes and sync** — подготовить изменения, создать коммит, получить удалённые изменения и отправить результат на GitHub.
- Автоматическая синхронизация по таймеру отключена.

## Automatic

Автоматические операции отключены: изменения отправляются только по команде пользователя.

| Настройка | Значение | Назначение |
|---|---|---|
| Use separate commit and push intervals | OFF | Не разделять расписание автоматического коммита и отправки. |
| Auto commit-and-sync interval (minutes) | `0` | Не выполнять автоматический Commit-and-sync по таймеру. |
| Auto commit-and-sync after stopping file edits | OFF | Не запускать синхронизацию автоматически после паузы в редактировании. |
| Start the automatic commit-and-sync timer from the latest commit | OFF | Не использовать время последнего коммита для запуска автоматического таймера. |
| Auto pull interval (minutes) | `0` | Не получать изменения с GitHub по расписанию. |
| Auto push interval (minutes) | Не используется | Параметр доступен при включённом разделении интервалов; отдельное расписание Push нам не нужно. |

Фильтры автоматического коммита (**Auto commit-and-sync glob mode**, **Globs for auto commit-and-sync**) не настраиваем: автоматический режим выключен.

## Commit

| Настройка | Значение | Назначение |
|---|---|---|
| Stage all changes when nothing is staged | ON | При обычном Commit автоматически подготовить все изменения, если ничего ещё не добавлено в Stage. На команду Commit all changes and sync эта настройка не влияет. |
| Commit message on manual commit | `vault backup: {{date}}` | Шаблон сообщения для коммита. Дата подставляется автоматически. |
| Commit message script | Пусто | Не запускать отдельный shell-скрипт для формирования сообщения. |
| {{date}} placeholder format | `YYYY-MM-DD HH:mm:ss` | Формат даты и времени в сообщении коммита. |
| {{hostname}} placeholder replacement | Пусто | На компьютере используется системное имя устройства по умолчанию. В текущем шаблоне hostname не используется. |
| List filenames affected by commit in the commit body | OFF | Не добавлять список изменённых файлов в тело каждого коммита. |

**Preview commit message** — кнопка предварительного просмотра сформированного сообщения; менять здесь нечего.

## Sync

### Pull

| Настройка | Значение | Назначение |
|---|---|---|
| Merge strategy | Merge | При Pull объединять удалённые коммиты с локальной историей обычным merge. |
| Merge strategy on conflicts | None (Git default) | При конфликте не отдавать автоматическое предпочтение ни локальной, ни удалённой версии. Конфликт разрешается вручную. |
| Pull on startup | OFF | Не выполнять Pull автоматически при запуске Obsidian. |

**Auto-stash changes when rebasing** относится к режиму Rebase. Мы используем Merge, поэтому этот параметр не требуется менять.

### Commit-and-sync

| Настройка | Значение | Назначение |
|---|---|---|
| Push on commit-and-sync | ON | После коммита отправлять изменения на GitHub. |
| Pull on commit-and-sync | ON | Перед Push получать изменения с GitHub. Это помогает синхронизировать удалённую историю перед отправкой. |
| Squash commits before push | OFF | Не объединять несколько локальных коммитов в один перед отправкой. |

Таким образом, кнопка **Commit all changes and sync** выполняет полный ручной цикл: Stage → Commit → Pull → Push.

## Editor

Отдельно настраивать редактор не требуется.

| Настройка | Значение | Назначение |
|---|---|---|
| Show merge conflict resolution | Both editing modes | Показывать подсветку конфликтов и средства их разрешения в обоих режимах редактора. |
| Signs | OFF | Не показывать цветные маркеры изменений возле строк. |
| Hunk commands | OFF | Не добавлять команды для Stage/Reset отдельных фрагментов файла. |
| Show line changes in the status bar | Disabled | Не показывать статистику изменений строк в строке состояния. |
| Line author information | OFF | Не показывать автора, дату и возраст каждой строки. |

## Views

### Source control view

| Настройка | Значение | Назначение |
|---|---|---|
| Automatically refresh source control view on file changes | ON | Автоматически обновлять Git-панель при изменении файлов. |
| Source control view refresh interval | `7000` ms | Подождать 7 секунд после изменения файла перед обновлением панели. |

### Diff view

| Настройка | Значение | Назначение |
|---|---|---|
| Diff view style | Split | Показывать сравнение двух версий рядом. |
| Split diff computation time limit (ms) | `50` | Лимит времени вычисления подробного сравнения. Оставляем стандартное значение. |

### History view

| Настройка | Значение | Назначение |
|---|---|---|
| Show author | Hide | Не показывать автора рядом с коммитами в панели истории. |
| Show date | ON | Показывать дату коммита в истории. |

## Interface

| Настройка | Значение | Назначение |
|---|---|---|
| Show informational notifications | ON | Показывать уведомления об успешных операциях Git. |
| Show error notifications | ON | Показывать уведомления об ошибках. |
| Show notifications when nothing changed | ON | Сообщать, если Commit или Push не обнаружил изменений. |
| Show status bar | ON | Показывать состояние Git в строке состояния Obsidian. |
| File menu integration | ON | Добавлять Stage, Unstage и Add to .gitignore в контекстное меню файла. |
| Show branch status bar | ON | Показывать текущую Git-ветку в строке состояния. |
| Show the count of modified files in the status bar | ON | Показывать количество изменённых файлов. |

## Identity

| Настройка | Значение | Назначение |
|---|---|---|
| Repository author name | Пусто | Использовать глобальное имя Git, если оно настроено. |
| Repository author email | Пусто | Использовать глобальную почту Git, если она настроена. |

Поля оставлены пустыми намеренно: коммиты уже отображаются на GitHub от правильного имени. Локальные значения для этого репозитория не нужны. Не следует путать эти поля с логином и паролем GitHub.

Поля **Username on your Git server** и **Git server password or access token** относятся к мобильной версии плагина; на настольном компьютере их настраивать не нужно.

## Advanced

| Настройка | Значение | Назначение |
|---|---|---|
| Update submodules | OFF | Не обновлять вложенные Git-репозитории. В нашем Vault они не используются. |
| Submodule recurse checkout/switch | OFF | Не выполнять дополнительные операции с вложенными репозиториями при переключении веток. |
| Limit file operations to the vault | OFF | Vault совпадает с корнем Git-репозитория, поэтому ограничение не требуется. |
| Git inactivity timeout (seconds) | `120` | Прерывать команду Git, если от неё нет вывода в течение 120 секунд. |
| Custom Git binary path | Пусто | Использовать Git, найденный в системном PATH. |
| Additional environment variables | Пусто | Дополнительные переменные окружения Git не нужны. |
| Additional PATH environment variable paths | Пусто | Дополнительные каталоги поиска программ не нужны. |
| Repository folder within the vault | Пусто | Git-репозиторий находится в корне Vault. |
| Custom Git directory path (instead of .git) | Пусто | Используется стандартный каталог `.git`. |
| Disable on this device | OFF | Плагин должен работать на этом устройстве. Это локальная настройка, она не отключает Git в самом репозитории. |

**Debugging → Copy debug information** используем только при диагностике. Скопированные данные могут содержать чувствительные настройки, поэтому их нельзя публиковать без проверки.

## Настройки Obsidian для разных устройств

Файлы настроек Obsidian исключены из Git правилом в корневом `.gitignore`:

```gitignore
.obsidian*
```

Поэтому каталоги `.obsidian-arch`, `.obsidian-windows` и обычный `.obsidian` не должны попадать в коммиты. Это правило не отключает Git-плагин: **Disable on this device** остаётся выключенным на устройствах, где мы используем Git.

## Источники

- [Git — исходный код настроек](https://github.com/Vinzent03/obsidian-git/blob/master/src/setting/settings.ts)
- [Git — значения настроек по умолчанию](https://github.com/Vinzent03/obsidian-git/blob/master/src/constants.ts)
- [Git — история изменений](https://github.com/Vinzent03/obsidian-git/blob/master/CHANGELOG.md)
- [Git — последняя подтверждённая версия 2.44.0](https://github.com/Vinzent03/obsidian-git/releases/tag/2.44.0)
