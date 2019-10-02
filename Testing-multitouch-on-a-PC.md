If you don't have a multitouch device you still can test multitouch gestures using one the following methods:
- StandardInput has a fake touch simulator when you hold **ALT** and click.
- If you have an iOS, Android, Windows Phone or Windows RT device you can use [TUIOInput](TUIOInput) and an app on your device to remotely send touch input.
  - [TuioPad](https://itunes.apple.com/us/app/tuiopad/id412446962) on iOS.
  - [TUIODroid](https://play.google.com/store/apps/details?id=tuioDroid.impl&hl=en) on Android.
  - [FreeTouch4WP](http://www.windowsphone.com/es-es/store/app/freetouch4wp/1060287b-caa2-401e-972e-2abc1eff505d) on Windows Phone.
  - *Need a link for a Windows Store app.*
- If you want to test Windows touch you can use [touchproxy](https://github.com/frog/touchproxy) to convert TUIO messages to touches.