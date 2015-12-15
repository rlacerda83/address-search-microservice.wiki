### Clone the repository and run composer install!

```
git clone https://github.com/rlacerda83/address-search-microservice.git
```

```
composer install
```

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

### Virtual host
Setup the virtual host:
- [NGINX] (http://laravel-recipes.com/recipes/26/creating-a-nginx-virtualhost)
- [Apache] (http://laravel-recipes.com/recipes/25/creating-an-apache-virtualhost)

[Configuration →](https://github.com/rlacerda83/address-search-microservice/wiki/Configuration)