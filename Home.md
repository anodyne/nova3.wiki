# Installing Nova NextGen

__Nova is currently in an alpha state and as such is unstable and not suitable for production environments.__

1. Clone the `anodyne/nova3` repository to your computer.
2. Run the following commands (these may need to be run as `sudo` depending on your server):
    1. `chmod -R 777 storage`
    2. `chmod -R 777 config`
3. Install composer (recommended to install globally; for more information, see [here](https://getcomposer.org/doc/00-intro.md))
4. Create a new database for Nova
5. Install dependencies
    - Run `composer install --no-dev` if you want to get the standard dependencies that a stock installation of Nova NextGen will get
    - Run `composer install` if you want to get the standard dependencies that a stock installation of Nova NextGen will get plus all the development dependencies as well (PHPUnit, Faker, Laravel Debugbar, etc.)
6. Navigate to the site and the setup process will take over

## Routes

You can view registered routes by running `php artisan route:list`. In the future, the Page Manager will be the way to do this. There is also a `routes.php` file at the root that you can use to add your own routes for testing and development purposes until the Page Manager has been built.

_This routes file will not be available in future versions of Nova 3 after the Page Manager has been built!_

## Updating

Because of the nature of Nova's development, you'll want to pull the latest source on a regular basis to get the stuff that's being worked on.

#### Before Pulling the Source

Before you pull the source from the repo, it's important to do the uninstall first. There are often lots of changes, some of which can be breaking and cause major problems with your system. Uninstall everything first.

#### After Uninstalling

After you've uninstalled the system, pull the source from the repo (either from the command line or through one of Github's tools), and then take the following steps:

1. Run `composer install` from the command line (use the `--no-dev` flag if you don't want to pull the development dependencies)
2. Navigate to the Setup Center at `/setup` and do a fresh install

_Note: it's important to do a `composer install` instead of `composer update`. The `install` command will use the lock file that's pulled down from the repo to install dependencies, but the `update` command will go out and pull the latest. In those situations, you could be pulling something that breaks Nova, so the safer option is to do `install` and let us handle the updating piece and verifying that things work as expected._