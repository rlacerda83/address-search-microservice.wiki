You must then modify your `composer.json` file and run `composer update` to include the latest version of the package in your project.

```json
"require": {
    "rlacerda83/address-search-microservice": "@dev"
}
```

Or you can run the `composer require` command from your terminal.

```
composer require rlacerda83/address-search-microservice:@dev
```

> At this time the package is still in a developmental stage and as such does not have a **stable** release.
> You may need to set your `minimum-stability` to `dev`.

### MongoDB Database
This package uses MongoDB as database.

1. Install MongoDB database - [https://docs.mongodb.org/v3.0/tutorial/install-mongodb-on-ubuntu/](https://docs.mongodb.org/v3.0/tutorial/install-mongodb-on-ubuntu/)
2. Install MongoDB PHP extension - `sudo apt-get install php5-mongo`

### Run migrations
```bash
- php artisan migrate:install
- php artisan migrate
```

### Seed database
```bash
- php artisan db:seed
```

### Cache
This package uses the Elocache, so you will need memcached or Redis. See more details at this [link](https://github.com/rlacerda83/lumem-elocache/wiki).

[Configuration →](https://github.com/rlacerda83/address-search-microservice/wiki/Configuration)