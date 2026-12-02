# Golang structures and algorithms

Набор примеров, структур и различных алгоритмов на языке Golang. Включает в себя тесты и примеры взаимодействия с различными проектами, представляющими собой базы данных, брокеры сообщений, объектные хранилища и т.д.

### Структура проекта golang_structures_and_algorithms

##### commonfunctions - Общие вспомогательные функции

##### configurationpatterns - Шаблоны написания конфигурационных опций

- builder - установка конфигурационных опций на основе шаблона "Строитель" (Builder pattern)
- fucnoptions - установка конфигурационных опций на основе "шаблона функциональных опций" (Functional options pattern)

##### errorshandling - Шаблоны группировки произвольного количества ошибок

##### generics - Примеры написания дженериков (Generic)

##### databaseinteractions - Примеры взаимодействий с API различных БД

- clickhousedb - Пример развёртывания СУБД Clickhouse в docker контейнере. Пример взаимодействия с СУБД Clickhouse.
- elasticsearchdb - Пример развёртывания СУБД Elasticsearch + Kibana в docker контейнере. Пример взаимодействия с СУБД Elasticsearch. _Про язык запросов **Query DSL** в формате JSON подробнее можно почитать здесь_ https://www.elastic.co/docs/explore-analyze/query-filter/languages/querydsl
- postgresdb - Пример развёртывания СУБД Postgres в docker контейнере. Пример взаимодействия с СУБД Postgres.
- sqlite3db - Пример взаимодействия с Sqlite3 DB
- redisdb - Пример взаимодействия с Redis DB

##### inmemorycache - Временное хранилище информации в памяти приложения (in-memory cache)

- withshards - простое шардирование, где количество шардов вычисляется на основе остатка от деления хэшей
- consistenthashing - согласованное хеширование, распределённая схема хеширования, которая позволяет распределять данные между узлами кластера, минимизируя перераспределение ключей при добавлении или удалении узлов

##### lineardatastructures - Линейные структуры данных

- doublylinkedlist - линейная структура данных типа "Двойной связанный список" (Doubly Linked List)
- linkedlist - линейная структура данных типа "Связанный список" (Linked List)
- queues - структуры данных типа "Очереди" (Queues) или типа "Синхронизированная очередь" (Synchronized queue)
- sets - структура данных типа "Множество" или "Набор" (Set)

##### stringspackage - Примеры работы со строками

##### structuraldesignpatterns - Примеры шаблонов структур и алгоритмов

- adapterpattern - шаблон "Адаптер" (Adapter)
- bridgepattern - шаблон "Мост" (Bridge)
- compositepattern - шаблон "Составной" (Composite)
- decoratorpattern - шаблон "Декоратор" (Decorator)
- facadepattern - шаблон "Фасад" (Facade)
- flyweightpattern - шаблон Легчайший (Flyweight)
- privateclassdata - шаблон "Данные частного класса" (Private class data)
- proxypattern - шаблон Прокси (Proxy)
- singletonpattern - шаблон Одиночка (Singleton)

##### syncpackage - Некоторые примеры работы с пакетом sync

##### testingpattern - Примеры шаблонов тестирования

##### timepackage - Примеры работы с пакетом time

##### workingswithfiles - Примеры работы с файлами

- checkfileexist - проверка существования файлов
- checkrwpermissions - проверка прав доступа файла на запись и чтение
- compressuncompressfile - упаковка и распаковка файла спомощью gzip
- copyfile - копирование байтов из исходного файла в целевой
- createfile - создание файлов
- openandclosefile - открытие и закрытие файла с различными атрибутами и правами доступа
- readwithscanner - чтение файла в режиме сканера
- renamefile - переименование файла
- seekpositionsfile - поиск позиции в файле
- usebufferedreader - использование буфера для чтения файла
- usebufferedwriter - использование буфера для записи в файл
- writebyteorstringtofile - запись среза байт или строки в файл

##### traversingdirectories - Примеры обхода директорий

##### filemonitoring - Мониторинг файлов

##### mechanicspipes - Механизмы конвейеров

- anonymouspipes - анонимные конвееры
- navigatingnamedpipes - навигация по именованным каналам

##### unixsocket - Unix сокеты

##### errorspackage - Некоторые примеры работ с ошибками

##### flagpackage - Пример работы с пакетом flag

##### certificategenerator - Пример генерации самоподписных сертификатов

##### miniogopackage - Пример взаимодействия с MinIO с помощью пакета minio-go

##### dbmigration - Примеры настройки пакетов для миграции базы данных

- golangmigrate - Пример работы с пакетом golang-migrate

##### messagebrokers - Примеры настройки пакетов для взаимодействия с различными брокерами сообщений

- confluentkafkagopackage - примеры работы с пакетом github.com/confluentinc/confluent-kafka-go/v2 предназначенным для взаимодействия с брокером сообщений kafka
- kafkagopackage - примеры работы с пакетом github.com/segmentio/kafka-go предназначенным для взаимодействия с брокером сообщений kafka (данный пакет предпочтительнее потому что не требует установки дополнения libdkafka)
- natsgo - примеры работы с пакетом github.com/nats-io/nats.go

##### mapmanipulation - примеры работы с картой (Map)

##### slicemanipulation - примеры работы со срезом (Slice)

##### algorithms - Примеры различных алгоритмов

- binarysearchalgorithm - алгоритм бинарного поиска;
- twopointeralgorithm - алгоритм двойного указателя (часто используется когда надо в срезе чисел найти два числа которые в сумме дают какое то определённое третье число):
- fastpointerandslowpointeralgorithm - алгоритм быстрого и медленного указателей подходит для обнаружение циклов в структуре данных linked list (связный список);
- dijkstrasalgorithm - алгоритм Дейкстры, поиск кратчайшего пути в графе где рёбра имеют неотрицательные веса.

##### zabbixintegration - примеры работы с пакетом обеспечивающим интеграцию с Zabbix

##### netboxintegration - примеры взаимодействия с netbox

##### graph - примеры построения графов

- edgelist - пример построения графа типа список рёбер (edge list);
- adjacencymatrix - пример построения графа типа матрица смежности (adjacency matrix);
- adjacencylist - пример построения графа типа список смежности (adjacency list).

##### someusefulsubmodules - примеры некоторых полезных/простых подмодулей

##### frameworks - примеры различных фреймворков

- go-zero - примеры создания веб-приложений и RPC-сервисов с помощью фреймворка go-zero

##### servicemonitoring - примеры приложений для мониторинга сервисов

- Prometheus and Grafana - пример развёртывания связки сервисов мониторинга prometheus и grafana
