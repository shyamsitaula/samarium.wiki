Once all the installation requirements have been met, follow the below steps to install khajanchi.

## Clone khajanchi code.

`git clone https://github.com/oitcode/khajanchi.git`

## Rename the application name (Optional)

You can rename Khajanchi if you wish to. For example in Ubuntu use `mv khajanchi bizstore` to use `bizstore` as the project root directory name instead of `khajanchi`.

## cd into khajanchi directory

This command works for Ubuntu. Use appropriate command for your operating system.

`cd khajanchi`

If you have renamed the root directory then use the name of the root directory instead of `khajanchi`.

## Install php dependencies through composer.

`composer install`

## Install npm dependencies through npm.

`npm install`

`npm run dev`

## Setup Mysql

Next you need to create a mysql database for your web application. Open your mysql server and run below command.

Step 1: Create the mysql database for your application.

`mysql> create database db_name;`


Step 2: If you want to create a new mysql user for your application create as below.

`mysql> CREATE USER 'db_user_name'@'localhost' IDENTIFIED BY 'use_good_password';`


Step 3: Now grant privileges to your mysql database to the user.

`mysql> grant all privileges on db_name.* to db_user_name@localhost;`

Make sure you use replace `db_name` and `db_user_name` to actual db name and db user name.

## Create .env file

Copy the .env.example file to .env and make required changes.

`cp env.example .ev`

Now, make sure you give the correct database name, database user and database password in the .env file.


## Generate application key

`php artisan key:generate`

## Launch the application

`php artisan serve`




