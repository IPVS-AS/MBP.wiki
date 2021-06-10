The MBP REST API is documented using the OpenAPI specification. The OpenAPI document is created automatically and can be accessed when the MBP is started. A Swagger UI is also automatically created and available when the MBP is running.

# Overview

* OpenAPI document: `http://[MBP-Host]:8080/MBP/v2/api-docs`
* Swagger UI: `http://[[MBP-Host]:8080/MBP/swagger-ui.html`

As the `admin` user, it is also possible to access them through `Main Navigation > Settings > REST API Documentation`.

<p align="center">
	<img alt="MBP REST api documentation" src="https://github.com/IPVS-AS/MBP/wiki/images/settings/rest-documentation.png" width="400">
</p>


# Authentication

Most endpoints of the API are restricted to authenticated users and cannot be used anonymously. The only exceptions are those endpoints that are necessary for the registration of new users and their authentication.
Formerly, users could authenticate themselves at the MBP by adding their credentials (username and password) as base64-encoded strings to the HTTP headers of all requests, as it is intended by the [basic access authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) method of HTTP. However, through [Pull Request #588](https://github.com/IPVS-AS/MBP/pull/588), the user system of the MBP changed: Now the MBP explicitly keeps track of user session by applying the database session state pattern, leading to a stateless and thus scalable application. When a user logs into the MBP, a session ID with limited lifetime is generated for this user and stored in the database. In order to authenticate itself against the MBP, the user needs to wrap this session ID into a HTTP cookie and embedd it into every subsequent HTTP request that is performed against the REST API of the MBP. On the basis of this cookie, the MBP is able to look up the pertained user and authenticate its HTTP requests.

In order to authenticate your HTTP requests against the REST API of the MBP, please follow the subsequently listed steps:

1. Execute the login request by providing the username and the password of the registered user that is supposed to be authenticated:
```curl 'http://.../MBP/api/users/login' \
  --data-raw '{"username":"admin","password":"12345"}'
```
