ClickHouse на Kubernetes
================================

Описание решения
----------------
Автоматическое развертывание single-node ClickHouse в Kubernetes.

Технические требования выполнены:
1. Single-node инсталляция (1 шард, 1 реплика)
2. Возможность указать версию ClickHouse через image tag
3. Список пользователей с паролями в конфигурации

Архитектура
-----------
- Ubuntu с Docker
- Minikube: Локальный Kubernetes кластер
- ClickHouse Operator: Автоматизация управления ClickHouse

Установленные компоненты
------------------------
1. Docker - контейнеризация
2. kubectl - CLI для Kubernetes
3. Minikube - локальный Kubernetes кластер
4. ClickHouse Operator - управление ClickHouse в K8s

Развертывание ClickHouse (сначала надо запустить minikube c помощью minikube start)
------------------------

Шаг 1: Применить Secret с паролями  
```bash
    kubectl apply -f clickhouse-secret.yaml
```
Шаг 2: Развернуть ClickHouse  
```bash
    kubectl apply -f clickhouse.yaml
```
Шаг 3: Дождаться готовности (2-3 минуты)  
```bash
    kubectl get pods -w  
    Дождитесь статуса "Running", затем нажмите Ctrl+C
```
Проверка статуса
----------------

Посмотреть все pod'ы:  
```bash
    kubectl get pods
```
Посмотреть статус ClickHouse Installation:  
```bash
    kubectl get clickhouseinstallations
```
Посмотреть логи:  
```bash
    kubectl logs -l clickhouse.altinity.com/chi=simple-clickhouse -f
```
Подключение к ClickHouse
-------------------------

Вариант 1: Через kubectl exec (CLI внутри pod'а)

    Найти имя pod'а:
    POD_NAME=$(kubectl get pods -l clickhouse.altinity.com/chi=simple-clickhouse -o jsonpath='{.items[0].metadata.name}')

    Подключиться:
    kubectl exec -it $POD_NAME -- clickhouse-client -u admin --password MySecurePassword123

Вариант 2: Через порт-форвардинг (HTTP доступ)

    Пробросить порт:
    kubectl port-forward svc/clickhouse-simple-clickhouse 8123:8123

    В другом терминале:
    curl "http://admin:MySecurePassword123@localhost:8123/?query=SELECT+version()"

Тестовые SQL запросы
--------------------

После подключения через clickhouse-client можете выполнить:

    Проверить версию:
    SELECT version();

    Создать базу данных:
    CREATE DATABASE test;

    Создать таблицу:
    CREATE TABLE test.example (
        id UInt32,
        name String,
        created DateTime DEFAULT now()
    ) ENGINE = MergeTree()
    ORDER BY id;

    Вставить данные:
    INSERT INTO test.example (id, name) VALUES (1, 'Hello ClickHouse');

    Выбрать данные:
    SELECT * FROM test.example;

Изменение конфигурации
----------------------

Изменить версию ClickHouse:
    
    Отредактируйте файл clickhouse.yaml:
    nano clickhouse.yaml
    
    Найдите строку:
    image: clickhouse/clickhouse-server:23.8
    
    Измените на нужную версию, например:
    image: clickhouse/clickhouse-server:24.1
    
    Примените изменения:
    kubectl apply -f clickhouse.yaml

Добавить нового пользователя:

    Отредактируйте файл clickhouse.yaml:
    nano clickhouse.yaml
    
    В секции configuration.users добавьте:
    newuser/password: "NewPassword789"
    newuser/networks/ip:
      - "0.0.0.0/0"
    
    Примените изменения:
    kubectl apply -f clickhouse.yaml

Управление Minikube
-------------------

Остановить кластер:
    minikube stop

Запустить кластер:
    minikube start

Удалить кластер:
    minikube delete

Статус кластера:
    minikube status

Проверить ресурсы:
    minikube config view

Удаление ClickHouse
-------------------

Удалить развертывание:
    kubectl delete -f clickhouse.yaml
    kubectl delete -f clickhouse-secret.yaml

Полностью очистить:
    minikube delete
    sudo rm -rf ~/clickhouse-k8s

Структура файлов
----------------

clickhouse-secret.yaml - Secret с паролями пользователей
clickhouse.yaml - Основной манифест ClickHouse Installation
README.md - Данная документация

Параметризация
--------------

Все параметры вынесены в конфигурационные файлы:
- Версия ClickHouse: image tag в clickhouse.yaml
- Пользователи и пароли: секция users в clickhouse.yaml
- Ресурсы: секция resources в clickhouse.yaml
- Хранилище: volumeClaimTemplates в clickhouse.yaml
