- Leave your .env file like this:
    ```
    APP_ENV=local
    APP_DEBUG=true
    APP_KEY=key_with_32_characters
    
    APP_LOCALE=en
    APP_FALLBACK_LOCALE=en
    
    CACHE_DRIVER=memcached
    SESSION_DRIVER=cookie
    QUEUE_DRIVER=database
  
    # API CONFIGURATION
    API_VENDOR=app
    API_PREFIX=api
    API_VERSION=v1
    API_NAME=Address Search
    API_CONDITIONAL_REQUEST=false
    API_STRICT=false
    API_DEFAULT_FORMAT=json
    API_DEBUG=false
    ```
- Edit the dabase config (config/database.php) file with your settings.

   ```php

return [

    'default' => 'mongodb',

    'connections' => [

        'mongodb' => [
            'driver'   => 'mongodb',
            'host'     => 'localhost',
            'port'     => 27017,
            'username' => '',
            'password' => '',
            'database' => 'Address',
        ],

    ],

    'migrations' => 'migrations',
];
   ```

[← Installation](https://github.com/rlacerda83/address-search-microservice/wiki/Installation) | [Search Services Management →](https://github.com/rlacerda83/address-search-microservice/wiki/Search Services)