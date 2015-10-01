### Parameters

Field            | Required | Type    | Description   
:----------------|:---------|:--------|:---------------------
name             | yes      | string  | Name
model_reference  | yes      | string  | Class that will be instantiated to search **(1)**
status           | no       | integer | Status - 0 or 1
country_code     | yes      | string  | Country Code

**(1)** - This field should be filled with the class path that will make the search for this service. Ex: The PostOfficeBrazil service is filled with **App\Services\AddressSearch\PostOfficeBrazil**. 

The base path for search service files is in **App\Services\AddressSearch**.

### API Methods

Request Type     | URL                      | Description   
:----------------|:-------------------------|:--------------------------- 
GET              | api/services-search      | Returns all services
GET              | api/services-search/id   | Returns the requested service
DELETE           | api/services-search/id   | Deletes the service
POST             | api/services-search      | Create new service based in the parameters tables
PUT              | api/services-search/id   | Update the requested company based in the parameters tables


[← Configuration](https://github.com/rlacerda83/address-search-microservice/wiki/Configuration) | [Company Services Management →](https://github.com/rlacerda83/address-search-microservice/wiki/Company Services Management)