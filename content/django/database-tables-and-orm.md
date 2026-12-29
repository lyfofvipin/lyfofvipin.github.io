---
date: '2025-07-30'
tags:
- django
- python
- database
- orm
title: Creating Database Tables and Understanding the ORM

---

# Creating Database Tables and Understanding the ORM

A model describes our data. To create the actual table, Django uses **migrations**.

## 1. The Default Database

A new Django project is configured to use **SQLite**.

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```

SQLite stores the whole database in one file, so no separate server is needed.

## 2. Making Migrations

```bash
python manage.py makemigrations
```

This reads our models and creates migration files inside the app's `migrations` folder.

## 3. Applying Migrations

```bash
python manage.py migrate
```

This applies the changes to the database. It also creates the tables for Django's built-in apps, such as users and sessions.

| Command | Purpose |
| --- | --- |
| `makemigrations` | Prepares the list of changes |
| `migrate` | Applies the changes to the database |
| `showmigrations` | Shows which migrations are applied |
| `sqlmigrate course 0001` | Shows the SQL of a migration |

## 4. Changing a Model

Suppose we add a field:

```python
duration = models.CharField(max_length=50, blank=True)
```

We run both commands again. If a new field is required and has no default, Django asks what value to use for existing rows.

## 5. What is the ORM?

**ORM** stands for Object Relational Mapper. It lets us work with the database using Python instead of writing SQL.

| Python | Database |
| --- | --- |
| Model class | Table |
| Class attribute | Column |
| Object | Row |

For example:

```python
Course.objects.filter(mode="Online")
```

This is similar to:

```sql
SELECT * FROM course_course WHERE mode = 'Online';
```

The table name `course_course` comes from the app name and the model name.

## 6. Why Use the ORM?

- We write less SQL.
- The same code works with databases such as PostgreSQL and MySQL in most cases.
- It helps protect against SQL injection.

## 7. Practical Assignment

1. Run `makemigrations` and `migrate`.
2. Open the generated migration file.
3. View its SQL using `sqlmigrate`.
4. Add a new field and migrate again.
