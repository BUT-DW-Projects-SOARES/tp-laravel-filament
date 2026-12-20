# Alert management with Filament

This Laravel 13 application uses Filament 5 to manage alerts, categories and tags. Each resource has a dedicated interface in the back office.

## Local setup

Use PHP 8.3 or later with SQLite support, Composer, Node.js and npm. Start in a fresh checkout. Copy `.env.example` to `.env` and keep the default SQLite connection. Create an empty `database/database.sqlite` file if it does not exist.

```sh
composer install
php artisan key:generate
php artisan migrate
npm ci
npm run build
php artisan serve --host=127.0.0.1 --port=8000
```

## Try it

Run `php artisan make:filament-user` to create a local account, then sign in at [the back office](http://127.0.0.1:8000/backoffice). Create a category and a tag, then use them when editing an alert.

The [panel provider](app/Providers/Filament/BackofficePanelProvider.php) defines the login screen and URL. The [resource classes](app/Filament/Resources) describe the forms and tables.

## Tests

Use a separate test database and run `php artisan test` from the repository root.
