# Architecture

## Overview

* Backend: Flask
* ORM/DB: SQLAlchemy + SQLite by default
* Views: Jinja2 templates
* Static: /static
* Tests: pytest + Flask test client

## Logical Components

* app.py

> App factory or direct app instance

> Routes: list, add, edit, delete users

> DB init & model registration

* Model: User

> id (int, PK), name (str), email (str), role (str)

* Templates

> templates/base.html: layout

> templates/list_users.html: list view

> templates/create_user.html, edit_user.html: forms