# E-Shoppy admin

The admin side of an online shop, built with Laravel 8.

## Features

- Admin login with protected routes
- Manage products, items, categories and brands
- Manage colours, sizes and coupons

## Built with

PHP, Laravel 8, MySQL, Blade, Laravel Mix

## Run locally

```sh
composer install
cp .env.example .env
php artisan key:generate
```

Set your database details in `.env`, then run:

```sh
php artisan migrate
php artisan serve
```
