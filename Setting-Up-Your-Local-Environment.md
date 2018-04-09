# Introduction

VATSIM UK uses and supports Laravel Homestead and PhpStorm for local development and deployment. This page details how to install and configure Homestead and PhpStorm, and how to deploy and configure the application within Homestead.

# Laravel Homestead

All the information and steps necessary to install Homestead should be available from the Laravel documentation, at [https://laravel.com/docs/master/homestead](https://laravel.com/docs/master/homestead). Unless you are familiar with or prefer a different provider, we advise using the VirtualBox provider.

Follow the links contained in the Laravel documentation to download and install VirtualBox (or your chosen provider) and Vagrant, and then add the Homestead box and install Homestead from the git repository.

You should be using MariaDB as the database, in order to match the VATSIM UK infrastructure. To do this, include the following line below the `provider` line in your `Homestead.yaml` file:

`mariadb: true`

Ensure you map the location of the Core repository on the host to the guest, in the `folders:` section of `Homestead.yaml`.

Similarly, you will also need to map a site in the `sites:` section, in order to access the deployment from your host operating system.

You may use the default `homestead` database, or configure one specifically for your Core deployment.

Ensure you read through the rest of the Homestead documentation to familiarise yourself with the system, and gain some helpful hints and tips.

# Deploying and Configuring Core on Homestead

To get started, SSH into your new Homestead box, and navigate to the mapped Core repository (i.e. the folder you mapped in the previous section).

## Installing Node

You should use `nvm` to manage the version of Node (and, more specifically, `npm`) which you use with the project. To install `nvm`, visit [https://github.com/creationix/nvm/blob/master/README.md](https://github.com/creationix/nvm/blob/master/README.md) and run the install script.

If a `.nvmrc` file is present in the project repository, you should simply change to the repository directory and run `nvm install`. If not, run `nvm install stable`.

## The `.env` File

Within Homestead, copy `.env.example` to `.env`. The following configuration options should be set/changed:

`APP_ENV=local` - ensure you set the application environment to `local`

`APP_DEBUG=true` - the application should be in debug mode while you develop, to give you information on any issues or errors that occur

`APP_DEBUGBAR=false` - for performance reasons, you should keep the debug bar to false unless you have a need for it

`APP_URL=<your_url>` - set the `APP_URL` to the same URL you configured in the `sites:` section of `Homestead.yaml`

`CACHE_DRIVER=file` - to keep things simple, you should use file caching

`SESSION_DRIVER=file` - to keep things simple, you should use session files

`QUEUE_DRIVER=sync` - to keep things simple, you should use the sync queue for jobs (all jobs will be processed immediately when they are fired, within the same request)

`MAIL_*` - these should be set to the appropriate Mailhog settings for local development (see the Homestead docs)

`SSO_*` - these should match the 'vACC or above' credentials from [https://forums.vatsim.net/viewtopic.php?f=134&t=65319](https://forums.vatsim.net/viewtopic.php?f=134&t=65319). You should keep the certificate all on one line, and replace any new lines with `\n`

## Installation/Deployment

Once the `.env` file has been configured, you can proceed to properly install and initialise the application.
1. Run `composer install` to install the PHP dependencies.
1. Run `php artisan key:generate` to generate an application key for your `.env` file. Do not use the same key from another system, or for another system.
1. Run `php artisan migrate` to migrate the database.
1. Run `npm install` to install the node dependencies.
1. Run `npm run dev` to compile the front-end assets/resources.
1. Confirm you can now visit the application and log in from your host machine, using credentials from [https://forums.vatsim.net/viewtopic.php?f=134&t=64909](https://forums.vatsim.net/viewtopic.php?f=134&t=64909).

## Gaining Admin Access

If you need to gain admin access to your local deployment, you will need to add the applicable `user_id` and `role_id` to the `mship_account_role` table. Be aware when using the wildcard role, as this will prevent you from identifying any permission or authorization errors.

# PhpStorm

Configuring PhpStorm to work with Homestead will make your life much, much easier. You will be able to debug scripts and run tests, including code coverage, from inside PhpStorm, with everything continuing to be hosted by and run on the Homestead VM.

## Configuring Xdebug

[WIP]

## Configuring PHPUnit

[WIP]