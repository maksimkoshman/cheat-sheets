# Git — шпаргалка

## Настройка
```bash
git config --global user.name "Имя"
git config --global user.email "email@example.com"
git config --global init.defaultBranch main
git config --list                       # посмотреть все настройки
```

## Создание и клонирование
```bash
git init                                # инициализировать репозиторий
git clone <url>                         # склонировать
git clone <url> <папка>                 # склонировать в указанную папку
git clone --depth 1 <url>               # shallow clone (без истории)
```

## Базовый цикл работы
```bash
git status                              # состояние рабочей директории
git status -s                           # краткий вид
git add <файл>                          # добавить в индекс
git add .                               # добавить всё
git add -p                              # интерактивно по кускам (patch)
git commit -m "сообщение"
git commit -am "сообщение"              # add + commit для отслеживаемых
git commit --amend                      # изменить последний коммит
git commit --amend --no-edit            # без изменения сообщения
```

## Просмотр изменений
```bash
git diff                                # неиндексированные изменения
git diff --staged                       # индексированные (== --cached)
git diff <ветка1> <ветка2>
git diff HEAD~3 HEAD                    # последние 3 коммита
git log                                 # история
git log --oneline --graph --all         # компактный граф всех веток
git log -p <файл>                       # история изменений файла
git log --author="Имя"
git show <hash>                         # подробности коммита
git blame <файл>                        # кто менял каждую строку
```

## Ветки
```bash
git branch                              # список локальных веток
git branch -a                           # включая удалённые
git branch <имя>                        # создать
git checkout <ветка>                    # переключиться (старый способ)
git switch <ветка>                      # переключиться (новый)
git switch -c <ветка>                   # создать и переключиться
git branch -d <ветка>                   # удалить (если смержена)
git branch -D <ветка>                   # удалить принудительно
git branch -m <старое> <новое>          # переименовать
```

## Слияние и rebase
```bash
git merge <ветка>                       # слить в текущую
git merge --no-ff <ветка>               # с явным merge-коммитом
git rebase <ветка>                      # перенести коммиты поверх
git rebase -i HEAD~5                    # интерактивный rebase
git rebase --continue                   # продолжить после конфликта
git rebase --abort                      # отменить
```

## Откат изменений
```bash
git restore <файл>                      # отменить в рабочей директории
git restore --staged <файл>             # убрать из индекса
git reset HEAD~1                        # откатить коммит, оставить изменения
git reset --soft HEAD~1                 # оставить в индексе
git reset --hard HEAD~1                 # удалить всё (осторожно!)
git revert <hash>                       # создать обратный коммит (безопасно)
git clean -fd                           # удалить неотслеживаемые файлы/папки
```

## Stash (временное сохранение)
```bash
git stash                               # припрятать изменения
git stash push -m "описание"
git stash list
git stash pop                           # вернуть и удалить из стэша
git stash apply                         # вернуть, но оставить
git stash drop                          # удалить из стэша
```

## Удалённые репозитории
```bash
git remote -v                           # посмотреть remote'ы
git remote add origin <url>
git remote set-url origin <url>
git fetch                               # подтянуть, но не сливать
git pull                                # fetch + merge
git pull --rebase                       # fetch + rebase
git push                                # отправить
git push -u origin <ветка>              # с привязкой к upstream
git push --force-with-lease             # безопасный force push
```

## Теги
```bash
git tag                                 # список
git tag v1.0.0                          # лёгкий тег
git tag -a v1.0.0 -m "release"          # аннотированный
git push origin v1.0.0
git push --tags
```

## Поиск
```bash
git grep "паттерн"                      # поиск в файлах
git log -S "строка"                     # коммиты, где появилась/исчезла строка
git log --grep="bug"                    # поиск по сообщениям
git bisect start / good / bad           # бинарный поиск регрессии
```

## Спасение и отладка
```bash
git reflog                              # история HEAD (восстановить потерянное)
git fsck --lost-found                   # найти "висячие" объекты
git cherry-pick <hash>                  # перенести коммит в текущую ветку
```

## Полезные алиасы (`~/.gitconfig`)
```ini
[alias]
    st = status -s
    co = checkout
    br = branch
    lg = log --oneline --graph --all --decorate
    last = log -1 HEAD
    unstage = restore --staged
```

## Что использовать часто (если забываешь)
- `git switch -c <ветка>` вместо `checkout -b`
- `git restore` вместо `reset` для отмены файлов
- `git push --force-with-lease` вместо `--force`
- `git pull --rebase` для линейной истории
- `git reflog` — спасение, если что-то потерял
