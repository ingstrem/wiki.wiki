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