# Data-Engineering-projects
Study projects: FastAPI, RabbitMQ, Redis, Kafka, Prometeus, ETL

**FastAPI и RabbitMQ: Обработка сообщений с помощью очередей**
Задача: Написать FastAPI-приложение (producer), которое принимает данные по HTTP и отправляет сообщение в очередь RabbitMQ. Написать consumer, который читает сообщения из очереди RabbitMQ и выводит их на экран (stdout).

**FastAPI + Redis «наборы последовательных чисел»**
Задача: Сделать минимальное API из двух роутов: Роут, который добавляет в Redis очередной “пакет” последовательных чисел (например 1..5, потом 6..10, потом 11..15…). Роут, который читает всё из Redis и отображает (возвращает JSON).

**Kafka topic + FastAPI route для публикации RSS источников**
Задача: Собрать минимальную связку FastAPI → Kafka → Consumer, где FastAPI публикует события, а consumer их читает и отображает. Модифицировать consumer: получать список RSS источников из Kafka (топик `rss_source`)

**Практическая работа: метрики Prometheus в FastAPI-сервисе RSS**
Задача: "Transport metrics" для fetch_one_feed: HTTP-статусы + исключения

