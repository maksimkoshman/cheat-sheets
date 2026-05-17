# Linux — шпаргалка

> Дополняет `bash.md`: здесь — системное администрирование, а не shell-команды.

## Информация о системе
```bash
uname -a                                # вся инфа о ядре
uname -r                                # версия ядра
hostnamectl                             # имя хоста, OS, ядро
cat /etc/os-release                     # дистрибутив и версия
lsb_release -a                          # то же (если установлен)
uptime                                  # время работы и load average
whoami                                  # текущий пользователь
id                                      # UID, GID, группы
who                                     # кто залогинен
last                                    # история логинов
date                                    # текущая дата/время
timedatectl                             # настройки времени и часового пояса
locale                                  # текущая локаль
```

## Железо и ресурсы
```bash
lscpu                                   # инфо о CPU
nproc                                   # количество ядер
free -h                                 # память (-h = human-readable)
df -h                                   # место на дисках
du -sh <папка>                          # размер директории
du -sh * | sort -h                      # размеры с сортировкой
lsblk                                   # блочные устройства (диски)
blkid                                   # UUID и тип файловых систем
fdisk -l                                # таблица разделов
lsusb                                   # USB-устройства
lspci                                   # PCI-устройства
dmidecode                               # подробно о железе (нужен root)
sensors                                 # температуры (lm-sensors)
```

## Пакетные менеджеры

### Debian / Ubuntu (apt)
```bash
sudo apt update                         # обновить индексы
sudo apt upgrade                        # обновить установленные пакеты
sudo apt full-upgrade                   # с удалением устаревших зависимостей
sudo apt install <пакет>
sudo apt remove <пакет>                 # удалить, оставить конфиги
sudo apt purge <пакет>                  # удалить полностью
sudo apt autoremove                     # удалить ненужные зависимости
apt search <запрос>
apt show <пакет>                        # подробности
dpkg -l                                 # список установленных
dpkg -L <пакет>                         # какие файлы установлены
dpkg -S <файл>                          # из какого пакета файл
sudo dpkg -i package.deb                # установить .deb
```

### RHEL / Fedora (dnf/yum)
```bash
sudo dnf update
sudo dnf install <пакет>
sudo dnf remove <пакет>
dnf search <запрос>
dnf info <пакет>
rpm -qa                                 # все установленные
rpm -qf <файл>                          # из какого пакета файл
```

### Arch (pacman)
```bash
sudo pacman -Syu                        # обновить всё
sudo pacman -S <пакет>                  # установить
sudo pacman -R <пакет>                  # удалить
sudo pacman -Rs <пакет>                 # с зависимостями
pacman -Ss <запрос>                     # поиск
pacman -Qi <пакет>                      # инфо
```

### Универсальные
```bash
snap install <пакет>
flatpak install <пакет>
```

## Пользователи и группы
```bash
sudo useradd -m -s /bin/bash <user>     # создать пользователя
sudo passwd <user>                      # задать пароль
sudo userdel -r <user>                  # удалить (с home)
sudo usermod -aG <группа> <user>        # добавить в группу
sudo usermod -l <new> <old>             # переименовать
groups <user>                           # группы пользователя
sudo groupadd <группа>
sudo groupdel <группа>
su - <user>                             # переключиться
sudo -i                                 # стать root
sudo -u <user> <команда>                # выполнить от имени user
visudo                                  # редактировать sudoers
```

## Права доступа (детально)
```bash
chmod 755 file                          # rwxr-xr-x
chmod u+x file                          # +execute для owner
chmod g-w file                          # -write для группы
chmod o= file                           # убрать все права для others
chmod -R 644 <папка>                    # рекурсивно
chown user:group file
chown -R user:group <папка>
umask 022                               # маска прав по умолчанию

# Цифры: 4=read, 2=write, 1=execute
# Спец. биты:
chmod +t <папка>                        # sticky bit (только владелец удаляет)
chmod u+s file                          # SUID (запуск от владельца)
chmod g+s file                          # SGID

# ACL (расширенные права)
getfacl file
setfacl -m u:user:rwx file
```

## systemd (службы)
```bash
systemctl status <сервис>
sudo systemctl start <сервис>
sudo systemctl stop <сервис>
sudo systemctl restart <сервис>
sudo systemctl reload <сервис>          # перечитать конфиг без рестарта
sudo systemctl enable <сервис>          # автозапуск
sudo systemctl disable <сервис>
sudo systemctl enable --now <сервис>    # включить и сразу запустить
systemctl is-active <сервис>
systemctl is-enabled <сервис>
systemctl list-units --type=service     # все сервисы
systemctl list-unit-files               # все unit-файлы
sudo systemctl daemon-reload            # после правки unit-файла
systemctl cat <сервис>                  # показать unit-файл
sudo systemctl edit <сервис>            # override-файл
```

### Минимальный unit-файл (`/etc/systemd/system/myapp.service`)
```ini
[Unit]
Description=My App
After=network.target

[Service]
Type=simple
User=appuser
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/run.sh
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Логи (journalctl)
```bash
journalctl                              # все логи
journalctl -u <сервис>                  # конкретный сервис
journalctl -f                           # следить в реальном времени (tail -f)
journalctl -n 100                       # последние 100 строк
journalctl --since "1 hour ago"
journalctl --since today
journalctl -p err                       # только ошибки и хуже
journalctl -k                           # сообщения ядра (== dmesg)
journalctl --disk-usage                 # сколько занимают логи
sudo journalctl --vacuum-time=7d        # удалить старше 7 дней
```

Также:
```bash
dmesg                                   # буфер ядра
dmesg -w                                # следить
tail -f /var/log/syslog                 # классические логи
```

## Сеть
```bash
ip a                                    # все интерфейсы и IP
ip r                                    # таблица маршрутизации
ip link set eth0 up/down                # включить/выключить интерфейс
ifconfig                                # устаревшее, но всё ещё работает
hostname -I                             # все IP хоста
ping <host>
traceroute <host>
mtr <host>                              # ping + traceroute
dig <host>                              # DNS-запрос
nslookup <host>
host <host>
ss -tulpn                               # открытые порты (замена netstat)
ss -tnp                                 # TCP-соединения с PID
netstat -tulpn                          # классика
lsof -i :8080                           # кто слушает порт
sudo tcpdump -i eth0                    # захват пакетов
curl ifconfig.me                        # внешний IP
```

### Файрвол
```bash
# ufw (Ubuntu)
sudo ufw status
sudo ufw enable / disable
sudo ufw allow 22
sudo ufw allow 80/tcp
sudo ufw deny from 1.2.3.4

# firewalld (RHEL/Fedora)
sudo firewall-cmd --list-all
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --reload

# iptables (низкоуровневое)
sudo iptables -L -n -v
```

## Процессы и нагрузка
```bash
ps aux                                  # все процессы
ps -ef --forest                         # дерево
pstree                                  # дерево красиво
top                                     # в реальном времени
htop                                    # удобнее
btop                                    # современный
iotop                                   # I/O нагрузка
iftop                                   # сетевая нагрузка
nethogs                                 # сеть по процессам
vmstat 1                                # статистика памяти/CPU каждую секунду
iostat -x 1                             # I/O по дискам
sar                                     # история нагрузки (sysstat)
uptime                                  # load average
nice -n 10 <команда>                    # запустить с пониженным приоритетом
renice 10 -p <PID>                      # изменить приоритет
kill -l                                 # список сигналов
```

## Файловая система и диски
```bash
mount                                   # все примонтированные FS
sudo mount /dev/sdb1 /mnt
sudo umount /mnt
cat /etc/fstab                          # автомонтирование при загрузке
sudo mkfs.ext4 /dev/sdb1                # создать FS
sudo fsck /dev/sdb1                     # проверка FS
sudo e2fsck -f /dev/sdb1
sudo tune2fs -l /dev/sdb1               # параметры ext FS
sync                                    # сбросить буферы на диск
ncdu                                    # интерактивный анализ места
```

### Свопы
```bash
swapon --show
sudo swapoff -a / swapon -a
free -h
```

## Cron (расписания)
```bash
crontab -l                              # список задач текущего user
crontab -e                              # редактировать
crontab -r                              # удалить все
sudo crontab -e -u <user>               # для другого user
```

### Формат crontab
```
# м  ч  день  месяц  день_недели  команда
  0  3  *     *      *            /path/to/backup.sh    # каждый день в 3:00
  */15 * *    *      *            command                # каждые 15 минут
  0  9  *     *      1-5          command                # будни в 9:00
  @reboot                          command                # при загрузке
  @daily                           command                # == 0 0 * * *
```

Современная альтернатива — systemd timers:
```bash
systemctl list-timers
```

## SSH
```bash
ssh user@host
ssh -p 2222 user@host
ssh -i ~/.ssh/key user@host
ssh-keygen -t ed25519 -C "comment"      # сгенерировать ключ
ssh-copy-id user@host                   # скопировать публичный ключ
ssh -L 8080:localhost:80 user@host      # локальный port forward
ssh -R 8080:localhost:80 user@host      # удалённый port forward
ssh -D 1080 user@host                   # SOCKS proxy
scp file user@host:/path
sftp user@host
```

### `~/.ssh/config`
```
Host myserver
    HostName 1.2.3.4
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

## Переменные окружения и shell
```bash
echo $SHELL                             # текущий shell
chsh -s /bin/zsh                        # сменить shell
cat /etc/shells                         # доступные

# Файлы инициализации:
~/.bashrc                               # интерактивный non-login
~/.bash_profile / ~/.profile            # login shell
/etc/environment                        # системные переменные
/etc/profile                            # системный login
source ~/.bashrc                        # перезагрузить
. ~/.bashrc                             # то же короче
```

## Архивы (краткое напоминание)
```bash
tar -czf a.tar.gz <папка>               # создать gzip
tar -xzf a.tar.gz                       # распаковать
tar -cJf a.tar.xz <папка>               # xz (лучше сжатие, медленнее)
tar -xf a.tar.zst                       # zstd
```

## Полезные команды-выручалки
```bash
sudo !!                                 # повторить последнюю с sudo
reset                                   # восстановить терминал
stty sane                               # то же
watch -n 2 <команда>                    # выполнять каждые 2 секунды
timeout 10 <команда>                    # убить через 10 секунд
yes | <команда>                         # отвечать "y" на всё
strace -p <PID>                         # системные вызовы процесса
ltrace -p <PID>                         # библиотечные вызовы
lsof -p <PID>                           # открытые файлы процесса
lsof | grep deleted                     # удалённые файлы, ещё открытые
fuser -v <файл>                         # кто использует файл
shred -u file                           # безопасное удаление
```

## Что использовать часто (если забываешь)
- `journalctl -u <сервис> -f` — отладка systemd-сервисов
- `ss -tulpn` вместо устаревшего `netstat`
- `systemctl enable --now <сервис>` — один шаг вместо двух
- `ncdu` или `du -sh * | sort -h` — найти что съело место
- `htop` / `btop` вместо `top`
- `ssh-copy-id` вместо ручного копирования ключей
- `~/.ssh/config` — алиасы для частых хостов
- `sudo !!` — забыл sudo? не перепечатывай
- `watch <команда>` — следить за изменением вывода
- Systemd timers вместо cron для новых задач
