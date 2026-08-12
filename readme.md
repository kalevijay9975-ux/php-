# PHP Web Application on AWS

A simple PHP-based Signup Web Application deployed on AWS Cloud using Nginx, PHP, and MariaDB/MySQL.

## Technologies Used

- AWS EC2
- Linux
- Nginx
- PHP
- MariaDB/MySQL
- HTML

## Project Structure

text
php-web-application/
├── signup.html
├── submit.php
└── README.md
```

## Project Overview

This application provides a signup form where users can enter:

- Name
- Email
- Website
- Comment
- Gender

The form sends the submitted data to `submit.php` using the HTTP POST method.

The PHP backend connects to the MariaDB/MySQL database and stores the submitted information in the `users` table inside the `FCT` database.

## Architecture

text
Internet
   |
   v
AWS EC2 Instance
   |
   +-- Nginx
   |
   +-- PHP
   |
   +-- MariaDB/MySQL
           |
           v
       FCT Database
           |
           v
       users Table
```

## Application Workflow

text
User
  |
  v
signup.html
  |
  | POST
  v
submit.php
  |
  v
PHP
  |
  v
MariaDB/MySQL
  |
  v
FCT.users
```

## AWS Deployment

The application was deployed on an AWS EC2 instance.

Required security group ports:

SSH  - 22
HTTP - 80


After deployment, the application can be accessed using:

text
http://50.19.56.203/signup.html
```

## Database

Database name:

FCT


Table:

users


Expected fields:

name
email
website
comment
gender

## Server Setup

### Install Nginx

```bash
sudo systemctl status nginx
```

### Install PHP

Verify PHP installation:

```bash
php -v
```

### Check MariaDB

```bash
sudo systemctl status mariadb
```

## Features

- HTML signup form
- PHP form processing
- MariaDB/MySQL database connectivity
- Data insertion into database
- AWS EC2 deployment
- Nginx web server



## Skills Demonstrated

text
AWS EC2
Linux
Nginx
PHP
MariaDB/MySQL
HTML
SQL
Cloud Deployment
Web Server Configuration
Database Connectivity

## Output
<p>Signup Page</p>

![](./signup)

<p>Submit page</p>

![](submit.png)



## Author

**Vijay Kale**

Cloud Computing / AWS Learner
