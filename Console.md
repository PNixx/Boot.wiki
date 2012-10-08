# Создание миграции
Открываем в консоли корневую директорию приложения. Для создания миграции выполняем следующий запрос:
`php console/migrate.php [operation] [params]`
## Операции (operation)
### Создание таблицы
Операция: **create_table**

`php console/migrate.php create_table [column:type]`
