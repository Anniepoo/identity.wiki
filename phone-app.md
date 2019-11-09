# notes on making a mobile app to go with pack(identity)

## alternatives to make a native app

* don't - make a mobile web app
* or, take your mobile web app and embed in native app - Richard Barrell says always a way to embed (eg apache cordova) 
* in a native app not built in cordova you can add a WkWebView or eq. on android WebView and just embed web app

##  qr codes on phone that don't send info to anywhere

[jsqrcode javascript to parse qrcode on phone](https://github.com/LazarSoft/jsqrcode)

 * Ways to make a custom QR reader
   * https://github.com/tanayseven/pitchy_bird   Uses Apache Cordova to make an apk app via web programming
   * https://code.tutsplus.com/tutorials/android-sdk-create-a-barcode-reader--mobile-17162
   * Unity allows deployment on many devices
   * React native is a better approach for mobile. Expo is a wrapper to make it easier to use. Here is a tutorial https://docs.expo.io/versions/v31.0.0/tutorials/create-floatyplane-game/
