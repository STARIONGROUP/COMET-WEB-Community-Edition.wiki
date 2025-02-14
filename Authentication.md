By default, the web application supports the Basic Authentication, where following information are provided at once:
- Server Address (if not specified via the configuration)
- UserName
- Password

With new WebServices feature, new authentication schemes are supported (JWT-based).

To enable the support of new authentication schemes, the configuration of the deployed application have to set to true the `ServerConfiguration:AllowMultipleStepsAuthentication` to true.

In case of an external authorization provider, like Keycloak (requires to have a WebServices-EE), we may specify the requires Client Secret to allow OpenId communication. This could be perfomed by specifying that secret via the `ServerConfiguration:ExternalAuthorizationClientSecret` value.
