### What is OpenID Connect

[OpenID Connect](https://openid.net/connect/) is a simple identity layer on top of the OAuth 2.0 protocol. It enables DGLux to verify users based on authentication performed by a 3rd party Authorization Server and to obtain basic profile information about the user. See the official OpenID Connect [Frequently Asked Questions](http://openid.net/connect/faq/) for more information.

## OpenID Provider

The first step to setting up OpenID Connect Authorization is to have an OpenID Connect Provider. This 3rd party authorization server is where DGLux will redirect the user to log in. Once they have logged in with the provider, the user is redirected back to a special end-point in DGLux.

Some example OpenID Providers (in no particular order) are [Auth0](https://auth0.com/), [Okta](https://www.okta.com/), and [KeyCloak](https://www.keycloak.org/). The setup of these, or other OpenID Connect Providers, is outside of the scope of this document. Currently DGLux does not support auto-discovery or dynamic-registration, however each OpenID Connect provider should have a similar process:

* Register a new application for the DGLux server within the OpenID Connect Provider. This process should generate a `clientId` and a `secret` which will need to stored for your DGLux configuration.
* Add (login) callback URL. Once the authentication provider has authorized a user, it will _only_ permit callbacks to URLs that you specify with them. There, you must specify the DGLux Server address with an additional path of /sso/openId. Example: If your DGLux Server is running on localhost:8443 you must specify: https://localhost:8443/sso/openId in their allowed callbacks.
* (Optional) You may also specify a logout URL which will redirect back to the root address of the dglux installation for example: https://localhost:8443/

Finally, you must also make note of the `issuer` address for the OpenID Connect Provider. This is often the custom domain provided for the application by your OpenID Provider, Examples: `https://dev-XXXXXX.okta.com/` or `https://MyApp.auth0.com`.

## DGLux Configuration

The DGLux server configuration must be updated to direct login requests to the OpenID Connect provider. To do so, the `server.json` file must be modified. Within the file make the following adjustments:

* Change the `"authType"` value to `"openId"
* At the bottom of the server.json file, add the following section:
```json
"openId": {
  "issuer": "<issuer URI from above>",
  "clientId": "<client_id from OpenID Connect Provider>",
  "secret": "<secret from the OpenID Connect Provider>"
}
```