Представьте ситуацию: вы обновляете конфигурационный файл Nginx и хотите перезапустить сервис — но только если файл действительно изменился. Запускать перезапуск при каждом прогоне плейбука расточительно и опасно для продакшена. Именно эту задачу решают хендлеры в Ansible.

Handler — это задача, которая запускается не в обычном потоке выполнения плейбука, а только по сигналу от другой задачи. Сигнал называется notify. Если задача, которая отправляет notify, не внесла изменений (то есть вернула статус `ok` вместо `changed`), handler не запустится вовсе.

Важная деталь: все хендлеры выполняются один раз в конце плея, даже если несколько задач уведомили один и тот же handler. Это предотвращает лишние перезапуски.

Хендлеры объявляются в секции `handlers` плейбука или роли. Задача сообщает о необходимости вызвать handler через ключ `notify`, значение которого совпадает с именем handler.

```
---
- name: Configure Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Copy nginx config
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx

    - name: Ensure nginx is running
      service:
        name: nginx
        state: started

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

Здесь задача `Copy nginx config` уведомляет handler `Restart nginx`. Если файл на целевом хосте уже совпадает с источником, Ansible вернёт `ok` — и handler не сработает. Если файл изменился — вернётся `changed`, и после завершения всех задач Nginx перезапустится.

Один handler можно вызвать из нескольких задач. Ansible всё равно выполнит его ровно один раз:

```
tasks:
  - name: Copy nginx.conf
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: Restart nginx

  - name: Copy ssl.conf
    copy:
      src: ssl.conf
      dest: /etc/nginx/conf.d/ssl.conf
    notify: Restart nginx
```

Даже если оба файла изменились, Nginx перезапустится один раз — в конце плея.

В редких случаях нужно запустить все накопленные handlers немедленно, не дожидаясь конца плея. Для этого используют специальный модуль `meta`:

```
- name: Flush handlers immediately
  meta: flush_handlers
```

Это полезно, когда следующая задача зависит от того, что сервис уже перезапустился.

Имя в `notify` должно совпадать с именем handler точно до символа, включая регистр и пробелы. Если написать `notify: restart nginx` вместо `notify: Restart nginx`, handler не вызовется, и Ansible не выдаст ошибку — он просто ничего не сделает. Поэтому принято давать handlers читаемые уникальные имена и проверять их написание.

