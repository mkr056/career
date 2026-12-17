`chown` (change owner) меняет владельца и группу.

# Синтаксис
```
chown alice deploy.sh            # сменить владельца
chown alice:devops deploy.sh     # сменить владельца и группу
chown -R alice:devops /var/app   # рекурсивно для каталога
```

# Флаги
- `-R` применяет изменения ко всем файлам и подкаталогам.