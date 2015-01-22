# Installing Nova NextGen

__Nova is currently in an alpha state and as such is unstable and not suitable for production environments.__

1. Clone the `anodyne/nova3` repository to your computer.
2. Make sure the following directories have permissions of 775
    - `storage/logs`
    - `storage/framework/sessions`
    - `storage/framework/views`
    - `storage/framework/cache`
3. Install composer (recommended to install globally; for more information, see [here](https://getcomposer.org/doc/00-intro.md))
4. Create a new database for Nova
5. Create a `.env` file in the Nova root and copy the contents in the section below into, replacing the information with your own database connection information
6. Run `composer install` from the Nova root
7. Run `php artisan migrate` from the Nova root (make sure that `php` is in your path, otherwise you'll get errors when trying to run PHP commands from the command line)

#### .env

```
APP_ENV=local
APP_DEBUG=true
APP_KEY=SomeRandomString

DB_HOST=localhost
DB_DATABASE=DbName
DB_USERNAME=DbUsername
DB_PASSWORD=DbPassword
DB_PREFIX=nova_

CACHE_DRIVER=file
SESSION_DRIVER=file

MAIL_DRIVER=MailDriver
MAIL_HOST=MailHost
MAIL_PORT=MailPort
MAIL_USERNAME=MailUsername
MAIL_PASSWORD=MailPassword
MAIL_SENDMAIL_PATH=MailSendmailPath
MAIL_ENCRYPTION=MailEncryption
```

## Routes

For now, you can view registered routes by viewing `nova/src/Foundation/Http/routes.php`. In the future, there will be a user interface for doing this. There is also a `routes.php` file at the root that you can use to add your own routes for testing and development purposes.

_This routes file will not be available in future version of Nova 3 after the Page Manager has been built!_

If you want to view all routes that have been registered, you can run the `php artisan routes` command from the command line.

## Updating

Because of the nature of Nova's development, you'll want to pull the latest source on a regular basis to get the stuff that's being worked on. After pulling the source (either from the command line or through one of Github's tools), you'll need to run a few commands to make sure you're using the latest code and database:

1. `composer install`
2. `php artisan migrate:reset`
3. `php artisan migrate`

_Note: it's important to do a `composer install` instead of `composer update`. The `install` command will use the lock file that's pulled down from the repo to install dependencies, but the `update` command will go out and pull the latest. In those situations, you could be pulling something that breaks Nova, so the safer option is to do `install` and let us handle the updating piece and verifying that things work as expected._