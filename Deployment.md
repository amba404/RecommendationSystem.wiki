# Инструкция по развёртыванию

### 1. Требования
1.1. Java версии не ниже 17

1.2. Работающий Telegram Bot

1.3. Актуальный файл БД транзакций клиентов

1.4. доступный Postgres версии не ниже 13

1.5. созданная БД Postgres для хранения рекомендуемых продуктов и правил их рекомендации 
### 2. Установка 
2.1. Клонируйте проект 
   
   ```git clone https://github.com/amba404/RecommendationSystem ```
    
2.2. перейдите в корень скачанного проекта и выполните сборку 
    
   ```./mvnw clean package```

### 3. Настройка

3.1. Разместите полученный файл БД транзакций в каталоге системы, доступном для чтения пользователю системы, под которым будет запущен сервис (см. п. 1.3)

3.2. Для запуска сервиса задайте переменные среды:
* TG_TOKEN=<telegram_bot_token> (см. п.1.2)
* TRANSACTIONS_DATASOURCE_URL=jdbc:h2:file:<path_to_transactions_db_file> (см. п. 1.3)
* RECOMMENDATION_DATASOURCE_URL=jdbc:postgresql://<pg_address>:<pg_port>/<db_name> (см. пп. 1.4 и 1.5)
* RECOMMENDATION_DATASOURCE_USERNAME=<user-name> (см. пп. 1.4 и 1.5)
* RECOMMENDATION_DATASOURCE_PASSWORD=<pass-word> (см. пп. 1.4 и 1.5)

Пример: 

* TG_TOKEN=9999999999:AAaaaAAAAAAAaaaaaaAAaaaaaAAAAAAaAAa
* TRANSACTIONS_DATASOURCE_URL=jdbc:h2:file:./db/transactions
* RECOMMENDATION_DATASOURCE_URL=jdbc:postgresql://localhost:5432/recommendations
* RECOMMENDATION_DATASOURCE_USERNAME=user
* RECOMMENDATION_DATASOURCE_PASSWORD=pass1234

### 4. Запуск сервиса
```
java -jar target/recommendation-system.jar
```

