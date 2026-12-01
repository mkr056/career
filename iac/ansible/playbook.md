Playbook — это YAML-файл, в котором описано, что и на каких серверах нужно сделать. Если inventory-файл отвечает на вопрос «где», то playbook отвечает на вопрос «что».

Playbook состоит из одного или нескольких play (пьес). Каждому play нужны `hosts` и список задач `tasks` (или `roles`), а `become` добавляют, когда задачам нужны повышенные привилегии.

```yaml
---
- name: Развернуть nginx
  hosts: webservers
  become: true
  vars:
    http_port: 80
    server_name: example.com

  tasks:
    - name: Установить nginx
      apt:
        name: nginx
        state: present
        update_cache: true

    - name: Развернуть конфиг
      template:
        src: templates/site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        mode: '0644'

    - name: Скопировать статику
      copy:
        src: files/index.html
        dest: /var/www/html/index.html

    - name: Запустить nginx
      service:
        name: nginx
        state: started
        enabled: true
```

- `hosts` — к каким группам из inventory применяется play. Можно указать `all`, имя группы или конкретный хост.
- `become: true` — выполнять задачи с повышенными привилегиями (sudo). Без этого модули, требующие root, завершатся ошибкой.
- `tasks` — список задач, выполняемых последовательно (!!) сверху вниз.

Модуль `ansible.builtin.apt` управляет пакетами на Debian/Ubuntu. Параметр `state: present` гарантирует, что пакет установлен; `state: absent` — что удалён; `state: latest` — что установлена последняя версия.

Модуль `ansible.builtin.copy` копирует файл с управляющей машины на целевой хост. Параметр `mode` задаёт права в восьмеричном формате. Если содержимое целевого файла совпадает с исходным, Ansible не копирует его повторно и не отмечает задачу как `changed`, если права и остальные заданные атрибуты тоже не требуют изменений.

Модуль `ansible.builtin.service` управляет системными службами через systemd (или другой init). Параметр `enabled: true` добавляет службу в автозапуск.

Модуль `ansible.builtin.template` работает как `copy`, но перед копированием обрабатывает файл через движок шаблонов Jinja2. Переменные в шаблоне записываются в двойных фигурных скобках.

Файл `templates/site.conf.j2`:

```
server {
    listen {{ http_port }};
    server_name {{ server_name }};
}
```

Шаблон кладут в `/etc/nginx/conf.d/`: блок `server` без обрамляющего `http` допустим только в подключаемом файле, а не в главном `nginx.conf`.

Переменные `http_port` и `server_name` Ansible подставит из секции `vars` playbook или из inventory. Это главное преимущество `template` перед `copy`: один шаблон покрывает все окружения — staging, production, — меняются только значения переменных.

Права записывайте строкой в кавычках: `mode: '0644'`. Незакавыченное `mode: 644` YAML прочитает как десятичное число, и на файле окажутся права `1204`.