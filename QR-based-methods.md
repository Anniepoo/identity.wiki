https://github.com/Mobisocial/Snap2Pass

WebTicket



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
 * Ways to make a custom QR reader
   * https://github.com/tanayseven/pitchy_bird   Uses Apache Cordova to make an apk app via web programming
   * https://code.tutsplus.com/tutorials/android-sdk-create-a-barcode-reader--mobile-17162
   * Unity allows deployment on many devices
   * React native is a better approach for mobile. Expo is a wrapper to make it easier to use. Here is a tutorial https://docs.expo.io/versions/v31.0.0/tutorials/create-floatyplane-game/
