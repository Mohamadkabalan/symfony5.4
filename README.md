# symfony5.4

A small shop demo in Symfony 5.4 (a bike catalogue, going by the sample images). Logged-in users browse products, add them to a session basket, check out with a form, and receive an order confirmation email.

**Built on** the [Symfony 5.4](https://symfony.com) website skeleton (MIT). The controllers, entities, migrations, authenticator and Twig templates are my own.

## Features

- **Login** with Symfony Security: a form-login authenticator (`LoginFormAuthenticator`) backed by a Doctrine `User` entity, plus logout. There is no registration page, so users have to be created in the database.
- **Product catalogue**: `/products` lists products and `/products/{id}` shows details. Unknown IDs return a custom 404 page.
- **Session basket**: add a product from its detail page, remove items, and see a running total at `/basket`.
- **Checkout** (`/checkout`): a Symfony Form for name, email and address. It saves an `Order` with its products (many-to-many), clears the basket and sends a templated confirmation email with Symfony Mailer.
- **Doctrine migrations** for users, products, orders and the order/product join table.
- **Front-end assets** with Webpack Encore (SCSS, Stimulus).

## Stack

PHP, Symfony 5.4, Doctrine ORM and Migrations, Twig, Symfony Mailer, Webpack Encore, MySQL 8, Docker Compose (PHP-FPM, Nginx, MySQL, phpMyAdmin).

## Running locally

```bash
docker compose up -d --build                      # site on :8000, phpMyAdmin on :8080
docker compose exec app composer install
docker compose exec app php bin/console doctrine:migrations:migrate
npm install && npm run build                      # or: npm run watch
```

Set `DATABASE_URL` and `MAILER_DSN` in `.env.local`, which is not committed. Add products and at least one user (with a hashed password, see `php bin/console security:hash-password`) to the database before logging in.

## Structure

```
src/Controller/   Auth, Products, Basket, Checkout, Home
src/Entity/       User, Product, Order
src/Security/     LoginFormAuthenticator
templates/        Twig views and the order email
migrations/       Doctrine migrations
```
