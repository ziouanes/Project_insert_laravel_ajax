# Laravel AJAX Client CRUD

A Laravel 7 application that manages a list of clients on a single page. Clients are added, edited and deleted through Bootstrap modals and jQuery AJAX requests, so the table updates without reloading the page.

## Features

- Client table with name, email, position and mobile number
- Add a client from a modal form; the new row is rendered server-side (`row` partial) and appended to the table
- Edit a client: the current data is loaded as JSON into an edit modal, and the updated row (`row_edit` partial) replaces the old one
- Delete a client with an AJAX call that returns a JSON confirmation and removes the row
- Server-side validation (all fields required)
- Heroku deployment configuration (`Procfile`)

## Tech Stack

- PHP ^7.2.5
- Laravel 7
- MySQL or any database supported by Laravel
- Blade, Bootstrap 4, jQuery 3.4.1

## Project Structure

```
app/client.php                               Client Eloquent model
app/Http/Controllers/clientcontrollerr.php   CRUD actions
database/migrations/..._create_clients_table.php
resources/views/client.blade.php             Main page with table, modals and AJAX scripts
resources/views/row.blade.php                Table row returned after insert
resources/views/row_edit.blade.php           Table row returned after update
routes/web.php
```

## Getting Started

### Prerequisites

- PHP 7.2.5 or newer and Composer
- A MySQL database

### Installation

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Set your database connection in `.env`, then:

```bash
php artisan migrate
php artisan serve
```

Open http://localhost:8000 in your browser.

## Usage

| Method | URI | Description |
| --- | --- | --- |
| GET | `/` | Client list page |
| POST | `/store` | Create a client (AJAX) |
| GET | `/edit-client/{id}` | Get a client as JSON |
| POST | `/update` | Update a client (AJAX) |
| GET | `/delete-client/{id}` | Delete a client (AJAX) |

The `Procfile` serves the `public/` folder with `heroku-php-apache2` for deployment on Heroku.
