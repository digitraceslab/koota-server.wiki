AWARE is an app which collects information form smartphones.  There is both an iOS and Android version, though they are slightly different.  The information they collect is configurable.  If you are part of a research study, it will automatically set some things.  If you are not, then a few basic things are started by default, but you can adjust as you see fit.  Either way, you can always see what data is currently being collected.

# Android app instructions

1. Install the Aware Framework android app from the Google Play store.
2. Give it the required permissions.  Open the app, and you should see a notification pop up saying "enable AWARE in accessibility settings".  Click on that and enable Aware.  This will be checked each time you open the app.
   * If you need to do this manually: Go to the phone settings and look for the accessibility options. Under the "accessibility" look for "AWARE" and click on this name. Turn on this option and click ok on the window that is prompted. Go back to the AWARE app.
3. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code.  You have to tap on the screen to make it register. After the QR scan has been read, a window is prompted about the Study Information, click "Sign up!".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
5. Check that you have joined a study from "AWARE study". It is below the list of sensors.
6. Enable some sensors.  If you are part of a study, this is done automatically, and if required it is locked and you can't change it.
7. Click the manual upload button in the app and check that data is sent to the server. 

## Uninstallation
* You can just uninstall the app, and all data collection will stop.
* Some data wil remain on the phone storage.  You can remove it this way: Settings -> Storage&USB -> Other -> Explore.  Click-and-hold on the AWARE folder, and delete it.

# iOS

1. Install the AWARE app in the phone. Application name in store: Aware Client iOS
2. Open the AWARE app and click "Allow" on the notifications that are prompted. 
3. Go to the main settings of the phone and search for "Background App Refresh", then make sure that this option is turned on, and that the Aware App is also turned on. 
4. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code. Tap on "tap to join study" at the bottom of the screen to join the study. After the QR scan has been read, a window is prompted about the Study Information, click "Join".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://data.koota.cs.aalto.fi/index.php/aware/v1/$device_secret_id/`.
5. Check that you have joined a study from "AWARE study". It is below the list of sensors.
6. If you are part of a study, everything is set automatically.
   * Enable some sensors.  If you are part of a study, this is done automatically, and if required it is locked and you can't change it.
7. Click the manual upload button in the app and check that data is sent to the server.


