This is a list of login methods.  Note it's a **list**, not detailed instructions for each. Link as appropriate.

## "Ordinary" methods
* Ordinary username/password
* email is username, so email/password
* passwordless - User is sent a OTP by email or SMS on each login
* password reset - User clicks 'forgot pw' and is sent an email with a link. This is a login method
* persistant cookie - the "remember me" checkbox

## 3rd party authentication methods
* OAuth
* OpenID
* [Google Authenticator](https://en.wikipedia.org/wiki/Google_Authenticator) - mobile login
* [Auth0](https://auth0.com/) , Stormpath, [Okta](https://developer.okta.com/), etc.

## "Something I am" methods that don't fit elsewhere
* knock patterns to access devices
* biometrics like typing patterns [TypingDNA](https://www.typingdna.com/demo-login.html?utm_source=Twitter&utm_medium=ads&utm_campaign=demo_growth)

## Methods involving QR codes
* premade QR code -  eg a physical product that comes with an account. Possession of QR code is credentials
* "Chinese" QR code - login page displays a QR code that must be scanned with a paired phone. Phone is paired via another QR code during registration.
* QR code as normal credentials - alternative to typing in uname/pw, can scan QR code.
* Display QR code on phone, hold up to desktop camera.

## Methods usually used for 2FA "something I have" that don't fit elsewhere
* Hardware keys and biometric devices
* apps like authy and 1pass - User pairs app with username. Then at login, opens app, which displays time-limited OTP, and types into website.
* Phone is paired by sending it a OTP, then entering on website. Login is send phone a OTP, then user enters in website.
* For access to site from mobile device - user installs site specific app and pairs with identity. App holds credentials.
* one time emergency recovery IDs usually replace 'something I have', but are actually 'something I know'.
* You could have one time recovery IDs writ large - a printed passbook of phrases







