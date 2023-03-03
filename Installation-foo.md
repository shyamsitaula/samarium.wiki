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

## Create mysql database

Next you need to create a mysql database for your web application. 

## Create .env file

Copy the .env.example file to .env and make required changes. Make sure you give the correct database name, database user and database password in the .env file.

## Generate application key

`php artisan key:generate`




