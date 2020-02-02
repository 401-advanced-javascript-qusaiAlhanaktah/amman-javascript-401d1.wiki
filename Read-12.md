# OAuth
## OAUTH2.0
**The first step of OAuth 2 is to get authorization from the user. For browser-based or mobile apps, this is usually accomplished by displaying an interface provided by the service to the user.**

_OAuth 2 provides several "grant types" for different use cases. The grant types defined are:_

* Authorization Code for apps running on a web server, browser-based and mobile apps
* Password for logging in with a username and password (only for first-party apps)
* Client credentials for application access without a user present
* Implicit was previously recommended for clients without a secret, but has been superseded by using the Authorization Code grant with PKCE.
_Each use case is described in detail below._
## Access Code
**The authorization code grant is used when an application exchanges an authorization code for an access token. After the user returns to the application via the redirect URL, the application will get the authorization code from the URL and use it to request an access token. This request will be made to the token endpoint.**

* Request Parameters
_The access token request will contain the following parameters._

* grant_type (required)
_The grant_type parameter must be set to “authorization_code”._

* code (required)
_This parameter is the authorization code that the client previously received from the authorization server._

* redirect_uri (possibly required)
_If the redirect URI was included in the initial authorization request, the service must require it in the token request as well. The redirect URI in the token request must be an exact match of the redirect URI that was used when generating the authorization code. The service must reject the request otherwise._