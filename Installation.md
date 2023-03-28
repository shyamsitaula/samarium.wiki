Once all the installation requirements have been met, follow the below steps to install khajanchi.

## Clone khajanchi code.

`git clone https://github.com/oitcode/khajanchi.git`

## Rename the application name (Optional)

Rename Khajanchi if you wish to.

`mv khajanchi project_name`

## cd into khajanchi directory

`cd project_name`

## Create .env file

`cp env.example .env`

Give correct database name, database user and database password in the .env file.

## Generate application key

`php artisan key:generate`

## Setup Mysql

`mysql> CREATE DATABASE db_name;`

`mysql> CREATE USER 'db_user_name'@'localhost' IDENTIFIED BY 'use_good_password';`

`mysql> GRANT ALL PRIVILEGES ON db_name.* TO db_user_name@localhost;`

Replace `db_name` and `db_user_name` to actual db name and db user name.

## Install php dependencies through composer.

`composer install`

## Install npm dependencies through npm.

`npm install`

`npm run dev`


## Run migrations.

`php artisan migrate`


## Launch the application

`php artisan serve`




