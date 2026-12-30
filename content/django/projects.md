---
date: '2025-09-20'
tags:
- django
- python
- authentication
- security
title: django-projects

---

# Course Management System

**Level:** Beginner

## About

A website where an institute lists its courses and staff manage them.

## Features

- List all courses and view course details
- Search courses by name and filter by mode
- Staff can add, edit and delete courses
- Upload a course image
- Paginate the list and show flash messages

## Suggested Models

- `Course`: course ID, name, description, mode, image

## Concepts Practised

Models, the ORM, views, templates, template inheritance, forms, CSRF, static files and the admin panel.

## Submission

- Source code in a GitHub repository
- `requirements.txt`
- A README with setup steps and screenshots

## Bonus

Students can enrol in a course.


# Online Quiz App

**Level:** Intermediate

## About

Users log in, take a quiz and see their score.

## Features

- Register, log in and log out
- Admin adds quizzes and questions
- Users answer questions and submit
- Calculate the score on the server
- Show each user their past attempts

## Suggested Models

- `Quiz`: title, description
- `Question`: quiz, text, four options, correct option
- `Attempt`: user, quiz, score, date

## Concepts Practised

Models, the ORM, views, templates, template inheritance, forms, CSRF, static files and the admin panel.

## Submission

- Source code in a GitHub repository
- `requirements.txt`
- A README with setup steps and screenshots

## Bonus

Add a timer using JavaScript and check the time limit on the server.

# Blog Platform

**Level:** Intermediate

## About

Users write posts and comment on other people's posts.

## Features

- Register and log in
- Create, edit and delete your own posts only
- Add comments
- Add a cover image
- Search and paginate posts

## Suggested Models

- `Post`: author, title, slug, content, image, date
- `Comment`: post, author, text, date

## Concepts Practised

Models, the ORM, views, templates, template inheritance, forms, CSRF, static files and the admin panel.

## Submission

- Source code in a GitHub repository
- `requirements.txt`
- A README with setup steps and screenshots

## Bonus

Add categories and likes.


# Library Management System

**Level:** Intermediate

## About

Librarians track books and who has borrowed them.

## Features

- Librarian adds and updates books
- Members search for books
- Issue and return books
- Block issuing when no copy is available
- Show overdue books

## Suggested Models

- `Book`: title, author, ISBN, total copies
- `Loan`: book, member, issue date, due date, return date

## Concepts Practised

Models, the ORM, views, templates, template inheritance, forms, CSRF, static files and the admin panel.

## Submission

- Source code in a GitHub repository
- `requirements.txt`
- A README with setup steps and screenshots

## Bonus

Calculate late fines.


# Expense Tracker

**Level:** Beginner to Intermediate

## About

Each user records expenses and sees where the money goes.

## Features

- Register and log in
- Add, edit and delete expenses
- Each user sees only their own data
- Filter by category and date
- Show total and category-wise spending

## Suggested Models

- `Category`: name
- `Expense`: user, category, amount, date, note

## Concepts Practised

Models, the ORM, views, templates, template inheritance, forms, CSRF, static files and the admin panel.

## Submission

- Source code in a GitHub repository
- `requirements.txt`
- A README with setup steps and screenshots

## Bonus

Show a spending chart and export to CSV.

