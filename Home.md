# Introduction

This is a simple web app to create and manage to do lists.

You can clone the repo [here](https://github.com/theoriginalvisagie/cmv-shopping-list)

# Setup:
## Step 1:
Clone the [repo](https://github.com/theoriginalvisagie/cmv-shopping-list)

## Step 2:
Add the following files to your project directory and update them as follows:

 - `root/.htaccess`
```htaccess
<IfModule mod_rewrite.c>
  RewriteEngine on
  RewriteRule ^$ public/ [L]
  RewriteRule (.*) public/$1 [L]
</IfModule>

```

- `public/htaccess`
```htaccess
<IfModule mod_rewrite.c>
  Options -Multiviews
  RewriteEngine On
  RewriteBase /<your-project-directory>/public
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteRule  ^(.+)$ index.php?url=$1 [QSA,L]
</IfModule>
```
**NB** be sure to replace `<your-project-directory>` with the folder name of your project

- `app/.htacess`
```htaccess
Options -Indexes
```
- `root/.env`
```env
DB_HOST=<your-batabase-host>
DB_USER=<your-batabase-username>
DB_PASS=<your-batabase-password>
DB_NAME=<your-batabase-name>

APP_ENV=development
APP_DEBUG=true

PROD_URL_ROOT=https://<production-url>
STAGE_URL_ROOT=https://<staging-url>
DEV_URL_ROOT=http://localhost/<your-project-name>
```

## Step 3:
Depending on if you are runnning the project in Docker or XAMPP you should be able to visit one of the following urls to view it:
- Docker: 
- XAMPP: `http://localhost/<your-project-name>`

# Getting Started:
[Here](https://github.com/theoriginalvisagie/cmv-shopping-list/wiki/Getting-Started) we go through the project directory and explain how to add new features/models.