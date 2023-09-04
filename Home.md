План выполнения проекта:
- [ ] Определиться с дистрибутивом
- [ ] Определиться с CPU, RAM, SSD
- [ ] Настроить ВМ
- [ ] Создать файл конфигурации (YAML)

```
programs:
nginx:
cmd: "/usr/local/bin/nginx -c /etc/nginx/test.conf"
numprocs: 1
umask: 022
workingdir: /tmp
autostart: true
autorestart: unexpected
exitcodes:
- 0
- 2
startretries: 3
starttime: 5
stopsignal: TERM
stoptime: 10
stdout: /tmp/nginx.stdout
stderr: /tmp/nginx.stderr
env:
STARTED_BY: taskmaster
ANSWER: 42
vogsphere:
cmd: "/usr/local/bin/vogsphere-worker --no-prefork"
numprocs: 8
umask: 077
workingdir: /tmp
autostart: true
autorestart: unexpected
exitcodes: 0
startretries: 3
starttime: 5
stopsignal: USR1
stoptime: 10
stdout: /tmp/vgsworker.stdout
stderr: /tmp/vgsworker.stderr
```
- [ ] Написать парсер конфиг-файла в yml на Питоне
- [ ] Определиться, где хранить значения конфига (структура данных)
- [ ] Используя модуль [subprocess](https://docs.python.org/3/library/subprocess.html), написать скрипт, который управляет процессами и поддерживает статус
- [ ] Сделать [логирование](https://docs.python.org/3/library/logging.html) - записывать все события в файл
- [ ] Написать [shell - оболочку](https://janakiev.com/blog/python-shell-commands/), используя следующие команды:
   - [ ] status: Отображение статуса всех наблюдаемых программ.
   - [ ] start <имя_программы>: Запуск определенной программы.
   - [ ] stop <имя_программы>: Остановка определенной программы.
   - [ ] restart <имя_программы>: Перезапуск определенной программы.
   - [ ] reload: Перезагрузка файла конфигурации без остановки основной программы.
   - [ ] exit: Остановка основной программы.
- [ ] Написать основную логику таскменеджера
   - [ ] Обработка перезапуска процессов
   - [ ] Проверка кодов завершения
   - [ ] Обработка тайм-аутов
   - [ ] Обработка сигналов
- [ ] Запуск таскменеджера в переднем плане