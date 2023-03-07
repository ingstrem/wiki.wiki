# Samba

## Подготовка

Установка:

`apt-get install samba`

Разрешаем автостарт сервиса:

`systemctl enable smbd`

И проверим, что сервис запустился: 

`systemctl status smbd`

### Создание первого ресурса и предоставление к нему гостевого доступа (анонимного)

smb
https://www.dmosk.ru/instruktions.php?object=samba-ubuntu