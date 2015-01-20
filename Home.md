# Installing Nova NextGen

__Nova is currently in an alpha state and as such is unstable and not suitable for production environments.__

1. Install composer (recommended to install globally; for more information, see [here](https://getcomposer.org/doc/00-intro.md))
2. Create a new database for Nova
3. Edit the `.env` file in the Nova root with your database credentials
4. Run `composer install` from the Nova root
5. Run `php artisan migrate` from the Nova root (make sure that `php` is in your path, otherwise you'll get errors when trying to run PHP commands from the command line)

## Routes

For now, you can view and edit routes directly by viewing and editing `nova/src/Foundation/Http/routes.php`. In the future, there will be a user interface for doing this.

## Updating

Because of the nature of Nova's development, you'll want to pull the latest source on a regular basis to get the stuff that's being worked on. At this stage in development, you'll also want to run a `composer install` every time you pull down from Github to make sure you're working with the latest dependencies.