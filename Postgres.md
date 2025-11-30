Есть несколько способов делать бэкап базы данных:

- SQL-дамп — сохранение структуры и данных в .sql-файл.
- Физическое копирование — дублирование файлов базы на диске.
- Снимки (snapshots) — резервное копирование средствами файловой системы или облака.
- Потоковая репликация — поддержание резервной базы в актуальном состоянии.

Ручной бэкап через pg_dump

```
pg_dump -U username -d database_name -F c -f backup.dump
```

Восстановеление базы
```
pg_restore -U username -d database_name -c backup.dump
```
### Автоматизация с cron
```
crontab -e
```
Добавляем задачу для создания бэкапа каждый день в 02:00:

```
0 2 * * * pg_dump -U username -d database_name -F c -f /backup/$(date +\%F).dump
```

5. Бэкапы в Docker
```
docker exec -t my_postgres pg_dump -U username -F c database_name > /backup/backup.dump
```
Восстановление из контейнера
```
docker exec -i my_postgres pg_restore -U username -d database_name -c < /backup/backup.dump
```
### Проверка бэкапов

Автоматическое создание копий не гарантирует их работоспособность, поэтому их нужно регулярно проверять.

Восстанавливайте бэкапы в тестовой среде раз в неделю.
Настройте уведомления (Telegram, email) о выполнении бэкапов.
Используйте контрольные суммы (sha256sum backup.dump) для проверки целостности файла.