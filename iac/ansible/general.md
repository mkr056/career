Ansible отличается от большинства систем управления конфигурацией одним принципиальным решением: на управляемых серверах не нужно ничего устанавливать. Это называется agentless-архитектурой. Такие инструменты, как Puppet или Chef, требуют запустить агент-процесс на каждом узле. Ansible же подключается к серверам по обычному SSH и выполняет задачи напрямую через Python, который уже есть в любом современном Linux-дистрибутиве.

Схема простая: есть управляющий узел — ваш ноутбук или CI-сервер, — и есть управляемые узлы. Ansible запускается только на control node, соединяется с managed nodes по SSH, выполняет нужные команды и отключается. Никаких фоновых процессов на серверах не остаётся.

**Как Ansible узнаёт, куда подключаться**
Список серверов описывается в inventory-файле. По умолчанию Ansible ищет его по пути `/etc/ansible/hosts`, но можно передать любой файл через флаг `-i`.

`ansible-playbook -i localhost, -c local playbook.yml -e app_name=payments -e http_port=9090`: Эта команда запускает сценарий `playbook.yml` локально на текущем компьютере без использования SSH и передаёт в него две переменные: `app_name` со значением `payments` и `http_port` со значением `9090`.

Простейший inventory в формате INI:

```
[webservers]
web1.example.com
web2.example.com ansible_user=ubuntu

[databases]
db1.example.com ansible_port=2222 ansible_user=admin

[production:children]
webservers
databases
```

Здесь несколько важных элементов:
- Группа — набор хостов в квадратных скобках, например `[webservers]`. Группы позволяют применять задачи сразу ко всем серверам нужного типа.
- Переменные хоста — параметры соединения, указанные рядом с именем/IP хоста: `ansible_user`, `ansible_port`, `ansible_host`.
- Группа групп — конструкция `[production:children]` объединяет несколько групп в одну родительскую.

Группы с одинаковым именем будут рассматриваться как одна группа (объединены).

`#` или `;`, — комментарии.

Inventory можно также писать в YAML:
```
all:
  children:
    webservers:
      hosts:
        web1.example.com:
        web2.example.com:
          ansible_user: ubuntu
    databases:
      hosts:
        db1.example.com:
          ansible_port: 2222
          ansible_user: admin
```

**Проверка соединения**
Убедиться, что Ansible видит хосты и может до них достучаться, помогает модуль `ping`: `ansible webservers -i inventory.ini -m ping`

Ожидаемый вывод:
```
web1.example.com | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
web2.example.com | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Типичная ошибка на этом этапе — `UNREACHABLE`. Причин обычно две: SSH-ключ не добавлен на целевой сервер, или в inventory указан неверный `ansible_user`. Проверьте, что вы можете подключиться вручную командой `ssh ansible_user@hostname` без пароля.

Специальная группа `all` всегда существует неявно и включает все хосты из inventory. Группа `ungrouped` содержит хосты, которые не попали ни в одну явную группу. Эти две группы создаются Ansible автоматически — их не нужно объявлять.