# Social Login

Also known as _3rd party authentication_ or _login with_, or just _OAuth_, these are methods that depend on a third party to authenticate the user.

## Problems

The method is an approximation of [single sign on](https://en.wikipedia.org/wiki/Single_sign-on) and hence, in theory, eliminates many of the problems of password proliferation. But compromise of the SSO account compromises all uses of the social Login method.

The method inherently provides at least some information to the authorization provider. Many of the providers are social media companies with poor privacy records and poor social responsibility records.

It's Annie's policy to not emphasize these methods.

## Authorization vs Authentication vs Pseudo-Authentication

The [cute diagram with android droids and people on wikipedia](https://en.wikipedia.org/wiki/OAuth#OpenID_vs._pseudo-authentication_using_OAuth) is really misleading.

Much better [explanation of OAuth2](https://aaronparecki.com/oauth-2-simplified/) here.
Only covers the client side. The server calls the id server with the access token and authenticates it.

Pack Identity is about **authentication** - establishing that an http endpoint is communicating with an _agent_ (could be a program, or a browser, or mobile app) of an _identity_. An example would be "good old signin" with username and password on a website.

**Authorization** is about establishing that a requester has permission from a user to use their stuff. An example is giving an app on your phone permission to read your Google Calendar.

Now, Google has a permission that is just 'tell application my email address'. If a user can give you that
permission, they've effectively demonstrated their identity. So authorization is _pseudo-authentication_ .

## Implementation

`OAuth2` has become enough of a defacto standard that there is little point in implementing OpenID.

`OAuth2` is an _authorization_ protocol. Atop it is `OpenID Connect`, an _authentication_ protocol.

If we do decide to implement, there are several FOSS projects which make the process simpler. At the cost of introducing a non-Prolog dependency, we can use one of these.

Alternatively, Jan has implemented OAuth2 for several projects. He says the swish client is the most mature.

Research into these is not complete, but here are some choicse:

 * [ORY Hydra](https://blog.gopheracademy.com/advent-2015/hydra-auth/) - an OS microservice OAuth in Go
 * [login-with](https://login-with.com/)

## Understanding

Some tutorials for understanding the OAuth2/OpenID Connect stack (some are for specific techs, but useful)

* add login via OAuth2  [simple guide to OAuth2 on web page](https://aaronparecki.com/oauth-2-simplified/#roles)
 * OAuth2 is the underlying protocol to get resource permission. Providers build "login with" atop it
   * [Login with Twitter](https://developer.twitter.com/en/docs/twitter-for-websites/log-in-with-twitter/guides/implementing-sign-in-with-twitter.html)
   * [Login with Google](https://developers.google.com/identity/sign-in/web/sign-in)
   * There is an OpenIDConnect solution in SWI-Prolog in the form of pack [google_client.pl(http://www.swi-prolog.org/pldoc/doc/_SWI_/pack/googleclient/prolog /google_client.pl).
   * Login using Github
   * Consider either using [login-with](https://login-with.com/) or just "porting" it.

## ORY Hydra resources

[ORY Hydra](https://blog.gopheracademy.com/advent-2015/hydra-auth/) - an OS microservice OAuth 

[ORY Hydra github](https://github.com/ory/hydra)

[Another ORY Hydra tutorial](https://www.ory.sh/run-oauth2-server-open-source-api-security)

[ORY Hydra docs](https://www.ory.sh/docs/hydra/)


OAuth2.0 - Authorization framework

OpenID Connect - authentication protocol atop OAuth2.0

Facebook Connect

"Single Signon" - 