# IJEE Single-Journal Publishing Platform

## Overview

IJEE Single-Journal Publishing Platform is a PHP/MySQL-based web application built to manage and publish content for a single academic journal under one unified website.

The system supports core journal operations including:

* Journal identity and description management
* Publication listing by volume and issue
* Article abstract rendering
* DOI, keywords, and references support
* Editorial board management
* Basic search and indexing functionality

This repository represents a cleaned, portfolio-ready public version of the platform’s core architecture and application logic.

---

# Technology Stack

* PHP (Backend logic)
* MySQL (Relational database)
* JavaScript (Frontend interaction)
* CSS (UI styling)
* Apache (Recommended deployment server)

---

# Directory Structure

```
/public
  index.php
  journal.php
  abstract.php
  editorials.php
  search.php
  /assets
    /css
    /js
    /images

/app
  /controllers
  /models

/config
  database.example.php

README.md
```

## Directory Explanation

* **/public** → Public entry files and pages
* **/assets** → Static resources (CSS, JS, images)
* **/app** → Application logic (controllers and models)
* **/config** → Configuration files (example only in public repo)

Sensitive production files, credentials, logs, and server-level directories are excluded from this public version.

---

# Local Development Setup

## Requirements

* PHP 7.4+ (8.x recommended if compatible)
* MySQL 5.7+ or MariaDB 10+
* Apache or Nginx

---

## 1. Clone Repository

```
git clone https://github.com/yourusername/ijee-single-journal-platform.git
cd ijee-single-journal-platform
```

---

## 2. Create Database

```
CREATE DATABASE ijee_db;
```

---

## 3. Configure Database Connection

Open:

```
/config/database.example.php
```

Example configuration:

```php
<?php
define('DB_HOST', 'localhost');
define('DB_NAME', 'ijee_db');
define('DB_USER', 'root');
define('DB_PASS', 'password');
```

Rename the file to:

```
/config/database.php
```

⚠️ Do not commit `/config/database.php` to GitHub.

---

## 4. Import Database Schema

Use phpMyAdmin or MySQL CLI to import the following schema.

---

# Database Schema

The system uses three primary tables:

* `journals`
* `publications`
* `editorials`

---

## Table: journals

```sql
CREATE TABLE journals (
  id INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  journal_name VARCHAR(11) NOT NULL,
  journal_name_full VARCHAR(150) NOT NULL,
  journal_category VARCHAR(50) NOT NULL,
  journal_description VARCHAR(6500) NOT NULL,
  journal_description_list VARCHAR(6200) NOT NULL,
  path VARCHAR(30) NOT NULL,
  journal VARCHAR(3) NOT NULL DEFAULT 'OLD',
  ISSN VARCHAR(50) NOT NULL,
  doij VARCHAR(200) NOT NULL,
  INDEX (journal_name)
);
```

Purpose: Stores journal metadata and identity configuration.

---

## Table: publications

```sql
CREATE TABLE publications (
  id INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  pub_name VARCHAR(500) NOT NULL,
  pub_issue VARCHAR(10) NOT NULL DEFAULT 'CURRENT',
  pub_volume VARCHAR(20) NOT NULL,
  pub_author VARCHAR(500) NOT NULL,
  pub_journal VARCHAR(300) NOT NULL,
  date_added TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  path VARCHAR(250) NOT NULL,
  pub_abstract VARCHAR(2000) NOT NULL,
  doi VARCHAR(100) NOT NULL,
  keyword VARCHAR(200) NOT NULL,
  reference VARCHAR(8000) NOT NULL,
  status VARCHAR(200) NOT NULL DEFAULT 'published',
  INDEX (pub_name),
  INDEX (pub_author)
);
```

Purpose: Stores all published articles including metadata, abstract, DOI, and file paths.

---

## Table: editorials

```sql
CREATE TABLE editorials (
  ID INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(500) NOT NULL,
  univ VARCHAR(500) NOT NULL,
  dept VARCHAR(500) NOT NULL,
  address VARCHAR(500) NOT NULL,
  journal VARCHAR(50) NOT NULL,
  path VARCHAR(150) NOT NULL,
  INDEX (journal)
);
```

Purpose: Stores editorial board members associated with the journal.

---

# Hosting Deployment (cPanel / Shared Hosting)

## 1. Upload Files

Upload project contents to:

```
public_html/
```

## 2. Create Database

In cPanel:

* Navigate to MySQL Databases
* Create database `ijee_db`
* Create database user
* Assign ALL PRIVILEGES

## 3. Import Database

* Open phpMyAdmin
* Select `ijee_db`
* Import the SQL schema

## 4. Configure Production Credentials

Update:

```
/config/database.php
```

Use your cPanel-provided DB credentials.

## 5. Set Permissions

Recommended:

* Directories → 755
* Files → 644

---

# Security Notes

The following should NOT be included in the public repository:

* Real database credentials
* .env files
* Logs and temporary directories
* Payment integrations (if applicable)
* Server-level folders (ssl, tmp, etc.)

All credentials should be rotated if previously exposed.

---

# My Contributions

* Backend system development (PHP)
* Relational database design (MySQL)
* Publication rendering and abstract logic
* Editorial board management structure
* Production hosting configuration

---

# License

This repository is shared for portfolio and demonstration purposes only.
