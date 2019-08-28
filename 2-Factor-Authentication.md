
General 2FA notes -
=========
2FA requires that the 2 factors come from 2 different of:
* Something I know (eg a password)
* Something I have (eg a phone)
* Something I am (eg biometric fingerprint)


Allow adding 2FA after the fact, many users don't want to set it up at first,
but allow web dev to force it.
Allow choices. Eg user A wants to use QR code, user B wants to use SMS

Allow 'trust this device' - sends the device (which might be a desktop) a cookie,
that makes it effectively 'something I have'.

Have timeouts to 2FA (after I send the OTP, it's only valid nn minutes). Do this with
both pairing and login.

SMS 2FA
=======

1. Pair phone - pack(identity) sends phone a OTP.  User enters OTP. Now this phone # is
a 'something I have'. 
2. User now signs on using normal password, then entering OTP

SMS 2FA is vulnerable to duplicated SIM card. Intruder convinces cell provider they're the user and obtains a duplicate SIM. They now have access to SMS 2FA.
[discussion on twitter](https://twitter.com/beka_valentine/status/1166748263808000001)

 * OFA via QR code.
   * User signs in normally the first time
   * User pairs phone by scanning QR code with QR reader on phone and getting persistent QR auth cookie with signed token(UName, Expires).
   * Use this to [make a QR code](https://developers.google.com/chart/infographics/docs/qr_codes).
   * User now visits site to log in.
   * They are shown a QR code with signed token(RandomNumberA, Expires).
   * Every 5  sec the page polls, and is sent one of
     * 'no'
     * a new QR code (if the old one will expire soon), 
     * a redirect URL with a signed token(RandomNumberA, Expires). 
   * User scans QR code with a QR reader and visits URL. 
   * If token hasn't expired, and phones cookie hasn't expired, we map RandomNumberA to UName locally.
   * the next 5 sec poll then is sent the redirect URL with signed token(RandomNumberA, Expires). 

