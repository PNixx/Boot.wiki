# Создание миграции
Открываем в консоли корневую директорию приложения. Для создания миграции выполняем следующий запрос:
`php console/create/migrate.php [operation] [params]`
## Операции (operation)
### Создание таблицы
Операция: **create_table**

`php console/create/migrate.php create_table_[table_name] [column:type] [column:type] [etc.]`

Поля id, data будут созданы автоматически, их не нужно прописывать в миграции.
Пример запроса:

`php console/create/migrate.php create_table_user login:varchar(50) password:varchar(255)`