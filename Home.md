# Installing Nova NextGen

__Nova is currently in an alpha state and as such is unstable and not suitable for production environments.__

1. Clone the `anodyne/nova3` repository to your computer.
2. Run the following commands (these may need to be run as `sudo` depending on your server):
    1. `chmod -R 777 storage`
    2. `chmod -R 777 config`
3. Install composer (recommended to install globally; for more information, see [here](https://getcomposer.org/doc/00-intro.md))
4. Create a new database for Nova
5. Create a `.env` file in the Nova root and copy the contents in the section below into it
6. Run `composer install --no-dev` from the Nova root

#### .env

```
APP_ENV=production
APP_DEBUG=true
APP_KEY=SomeRandomString
```

## Routes

For now, you can view registered routes by viewing `nova/src/Foundation/Http/routes.php`. In the future, there will be a user interface for doing this. There is also a `routes.php` file at the root that you can use to add your own routes for testing and development purposes.

_This routes file will not be available in future version of Nova 3 after the Page Manager has been built!_

If you want to view all routes that have been registered, you can run the `php artisan routes` command from the command line.

## Updating

Because of the nature of Nova's development, you'll want to pull the latest source on a regular basis to get the stuff that's being worked on. After pulling the source (either from the command line or through one of Github's tools), you'll need to do a few things to make sure you're using the latest code and database:

1. Run the following commands:
    1. `composer install --no-dev`
    2. `php artisan cache:clear`
    3. `php artisan migrate:reset`
2. Delete the following files:
    1. `config/database.php`
    2. `config/mail.php`
    3. `config/session.php`

_Note: it's important to do a `composer install` instead of `composer update`. The `install` command will use the lock file that's pulled down from the repo to install dependencies, but the `update` command will go out and pull the latest. In those situations, you could be pulling something that breaks Nova, so the safer option is to do `install` and let us handle the updating piece and verifying that things work as expected._