# IWNO10: Управление секретами в контейнерах

## Цель работы

Целью работы является знакомство с методами управления секретами в контейнерах.

## Задание

Создать многосервисное приложение с контейнерами, использующими секреты.

## Выполнение

Работа выполняется на базе лабораторной работы containers08. Создаю репозиторий containers10 и копирую его себе на компьютер. В папку containers10 скопировал содержимое проекта containers08.

### 1. Настройка docker-compose.yml

Определяем 3 сервиса:

- frontend - nginx
- backend - php
- database - MariaDB

```docker-compose
services:
  frontend:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./site:/var/www/html
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
    networks:
      - frontend
  backend:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      MYSQL_HOST: database
      MYSQL_DATABASE: my_database
      MYSQL_USER: user
      MYSQL_PASSWORD_FILE: userpassword
    networks:
      - backend
      - frontend
  database:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: my_database
      MYSQL_USER: user
      MYSQL_PASSWORD: userpassword
    networks:
      - backend
      - frontend

networks:
  frontend: {}
  backend: {}
```

### 2. Обнавляем Dockerfile

Добляем поддержку **pdo_mysql**, чтобы php мог работать с базой данных.

```docker
FROM php:7.4-fpm AS base

# install pdo_mysql extension
RUN apt-get update && \
    apt-get install -y libzip-dev && \
    docker-php-ext-install pdo_mysql

# copy site files
COPY site /var/www/html
```
### 3. Работаем с PHP файлами

#### 3.1 modules/database.php

До этого у нас была база данных SQLite, где подключение выполнялось через путь к файлу. В обновлённом используется MySql, конструктор был изменён для приёма строки подключения (dsn), username и password.

```php
public function __construct(string $dsn, string $username, string $password) {
    $this->pdo = new PDO($dsn, $username, $password);
    $this->pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
}
```

#### 3.2 index.php

```php
$dsn = "mysql:host={$config['db']['host']};dbname={$config['db']['database']};charset=utf8";

$db = new Database(
    $dsn, 
    $config['db']['username'],
    $config['db']['password']);
```

Формируется строка подключения (DSN) и передаётся в класс базы данных

#### 3.3 config.php

Файл config.php содержит настройки для подключения к базе данных

```php
$config['db']['host'] = getenv('MYSQL_HOST');
$config['db']['database'] = getenv('MYSQL_DATABASE');
$config['db']['username'] = getenv('MYSQL_USER');
$config['db']['password'] = getenv('MYSQL_PASSWORD');
```

Сейчас мы используем переменные окружения вместо жёстко прописанных данных.

### 4. Проверка работы 

Проверяю, работает ли приложение до внедрения секретов. Но перед этим конфигурационный файл для nginx взял из лабораторной работы containers07.

```bash
docker compose up --build
```

![img](img/image2.png)


### 5. Защита секретов

Создал папку secrets и добавляю в нее файлы:

root_secret - пароль суперпользователя;
user - имя пользователя базы данных;
secret - пароль пользователя базы данных.

#### 5.1 Подключаем secrets в docker-compose

В конец файла добовляю:

```docker
secrets:
  root_secret:
    file: ./secrets/root_secret
  user:
    file: ./secrets/user
  secret:
    file: ./secrets/secret
```

Мы добовляем секреты, чтобы Docker мог их передавать контейнерам. 

Для сервиса database обновил секцию environment:

```docker
environment:
  MYSQL_ROOT_PASSWORD_FILE: /run/secrets/root_secret
  MYSQL_DATABASE: my_database
  MYSQL_USER_FILE: /run/secrets/user
  MYSQL_PASSWORD_FILE: /run/secrets/secret
```

Также обновил сервис backend:

environment:
  MYSQL_HOST: database
  MYSQL_DATABASE: my_database

#### 5.2. Обновляю config.php 

```php
$config['db']['host'] = getenv('MYSQL_HOST');
$config['db']['database'] = getenv('MYSQL_DATABASE');
$config['db']['username'] = file_get_contents('/run/secrets/user');
$config['db']['password'] = file_get_contents('/run/secrets/secret');
```

### 6. Запуск и тестирование  

Проверяю образ сервиса containers10-backend на их безопасность с помощью docker scout:

```bash
docker scout quickview containers10-backend
```

![img](img/image3.png)

Образ был проверен с помощью Docker Scout. Были выявлены уязвимости, характерные для базового образа PHP 7.x, что впринципе нормально для такого проекта. Рекомендуется обновить базовый образ до PHP 8 для повышения безопасности.

## Ответы на вопросы
### 1. Почему плохо передавать секреты в образ при сборке?

Так как они попадают внутрь Docker Image и остаются в слоях. Любой человек, который получит доступ к образу сможет извлечить пороли.  

### 2. Как можно безопасно управлять секретами в контейнерах?

Для началы секреты не должны храниться в коде или образе. Их нужно передавать через переменные окружения(это +- нормально, но тоже не особо безопасно), через внешние менеджеры секретов, Docker Secrets и тд. Самое главное секреты должны жить отдельно от образа. 

### 3. Как использовать Docker Secrets для управления конфиденциальной информацией?

Docker Secrets используется в Swarm-режиме. Секрет создаётся отдельно и передаётся как файл.

#### Пример

##### 1.Создал папку secrets и добавляю в нее файлы:

root_secret - пароль суперпользователя;
user - имя пользователя базы данных;
secret - пароль пользователя базы данных.

##### 2. Подключаем в docker-compose

##### 3. Контейнер читает файл

```docker
environment:
  MYSQL_ROOT_PASSWORD_FILE: /run/secrets/root_secret
  MYSQL_DATABASE: my_database
  MYSQL_USER_FILE: /run/secrets/user
  MYSQL_PASSWORD_FILE: /run/secrets/secret
```

## Вывод

В ходе лабораторной работы было создано многосервисное приложение с использованием Docker Compose, включающее frontend, backend и базу данных. Были изучены и применены методы управления секретами, позволяющие безопасно передавать конфиденциальные данные в контейнеры. Пароли и логины были вынесены из кода и переменных окружения и заменены Docker Secrets. Также была проверена работа приложения и взаимодействие между сервисами в контейнерной сети. В завершение выполнен анализ безопасности образа с помощью Docker Scout, что позволило оценить уровень уязвимостей.




