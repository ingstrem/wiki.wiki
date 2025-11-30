2. Показать все базы данных
После входа в систему,  с ролью `userAdmin` или `userAdminAnyDatabase` пользователь может видеть все базы данных с помощью команды, такой как:
```
show dbs
```

Создание пользователя 
```bash
db.createUser(
   {
     user: "curator",
     pwd: "anypass",
     roles: [
       { role: "readWrite", db: "nest_mongo_db" },
       { role: "dbAdmin", db: "nest_mongo_db" }
     ]
   }
)
```