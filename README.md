# Lifesports

A sports field booking web app written in PHP with a custom MVC structure. It has three roles: admin, field manager and customer. The interface is in Indonesian.

## Features

- Public field list and field detail pages
- Customers book a time slot, upload proof of transfer and leave a review
- Field managers manage their fields, handle bookings, view payments and reports
- Admins manage users and categories, and monitor fields, bookings, payments and reports

## Run locally

You need PHP with PDO MySQL, MySQL, and Apache with `mod_rewrite`.

1. Put the project in your web server folder as `lifesports`.
2. Create a MySQL database named `lifesports`.
3. Adjust the database credentials and `BASEURL` in `config/database.php`.
4. Open `http://localhost/lifesports/public`.

The database schema is not included in this repository, so you have to create the tables yourself. The queries in `app/Model` show which tables and columns are used. Some include paths use `app/Core` while the folder is `app/core`, so the app only works as is on a case-insensitive file system such as Windows.

## Built with

PHP, MySQL, HTML, CSS.
