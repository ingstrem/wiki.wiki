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