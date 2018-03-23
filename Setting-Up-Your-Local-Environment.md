## Introduction

VATSIM UK uses and supports Laravel Homestead and PhpStorm for local development and deployment. This page details how to install and configure Homestead and PhpStorm, and how to deploy and configure the application within Homestead.

## Laravel Homestead

All the information and steps necessary to install Homestead should be available from the Laravel documentation, at [https://laravel.com/docs/master/homestead](https://laravel.com/docs/master/homestead). Unless you are familiar with or prefer a different provider, we advise using the VirtualBox provider.

Follow the links contained in the Laravel documentation to download and install VirtualBox (or your chosen provider) and Vagrant, and then add the Homestead box and install Homestead from the git repository.

You should be using MariaDB as the database, in order to match the VATSIM UK infrastructure. To do this, include the following line below the `provider` line in your `Homestead.yaml` file:

`mariadb: true`

Ensure you map the location of the Core repository on the host to the guest, in the `folders:` section of `Homestead.yaml`.

Similarly, you will also need to map a site in the `sites:` section, in order to access the deployment from your host operating system.

You may use the default `homestead` database, or configure one specifically for your Core deployment.

Ensure you read through the rest of the Homestead documentation to familiarise yourself with the system, and gain some helpful hints and tips.

## Deploying and Configuring Core on Homestead