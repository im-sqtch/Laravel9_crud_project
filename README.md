# Laravel 9 CRUD: Student Records

A CRUD app in **Laravel 9** for managing student records with photo uploads.

> Learning project from 2022, kept public as part of my Laravel history. For my current work, see [TaskEz](https://github.com/im-sqtch/taskez) and my [profile](https://github.com/im-sqtch).

## What it does

- Create, list, edit and delete students (name, email, photo)
- Server-side validation, including image type and a 2 MB size limit
- Replacing a photo removes the old file from storage
- Eloquent model, migration and resource-style controller

## Stack

Laravel 9 · PHP 8 · Eloquent · Blade · MySQL

## Run locally

```bash
composer install
cp .env.example .env && php artisan key:generate
# set DB_* in .env
php artisan migrate
php artisan serve
```

## Author

**Gabriel Bomtempo**, Full Stack Developer (Laravel, PHP, React, Vue.js) · [LinkedIn](https://www.linkedin.com/in/gabriel-laraveldev/)
