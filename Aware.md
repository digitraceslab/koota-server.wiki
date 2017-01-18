AWARE is an app which collects information form smartphones.  There is both an iOS and Android version, though they are quite different.  The information the apps collect is configurable.  If you are not a part of a research study, you need to configure most of the settings (but some basic things are pre-configured).  If you are part of a study, then it can configure many more things for you.  Either way, you can always see what data is currently being collected.

# Android app instructions

## Installation.

There are two options:
* Install the app "Aware Framework" from the Google Play store.  This is not recommended, since some recent changes have made it insecure.
* Install our own version: https://koota.cs.aalto.fi/static/niima.apk .  Since this is not in the Google Play store, it is not updated automatically.  However, we can be more sure that it will work for a longer time.

## Linking

1. On Koota, create a new device for "Aware devivce" device.
1. Start the app.
2. Give it the required permissions.
   * Open the app, and you should see a notification pop up saying "enable AWARE in accessibility settings".  Click on that and enable Aware.  This will be checked each time you open the app.
   * *If that doesn't work:* If you need to do this manually: Go to the phone settings and look for the accessibility options. Under the "accessibility" look for "AWARE" and click on this name. Turn on this option and click ok on the window that is prompted. Go back to the AWARE app.
3. Configure with QR code: The QR scanning does not work all the time, but try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code.  You have to tap on the screen to make it register. After the QR scan has been read, a window is prompted about the Study Information, click "Sign up!".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
5. Check that you have joined a study from the "AWARE study" settings. It is below the list of sensors.
6. Enable some sensors.  If you are part of a study, this is done automatically.  If you are part of a study, it may also lock things so that you can't edit the settings.
7. Click the manual upload button in the app and check that some data is sent to the server. 
8. If all of the above works, then great.  It should be configured.
9. You can now go and adjust the sensors, turning them on and off.

## Uninstallation
* You can just uninstall the app, and all data collection will stop.
* Some data wil remain on the phone storage.  You can remove it this way: Settings -> Storage&USB -> Other -> Explore.  Click-and-hold on the AWARE folder, and delete it.

# iOS

Note: these instructions may not be correct!

1. Install the AWARE app in the phone. Application name in store: "Aware Client"
1. On the server, create a device of type "Aware Client (iOS)"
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

# Troubleshooting
In general, for all of these moblie apps, running in the background is a big problem.  Phones are designed to be very conservative in battery consumption, and that includes killing anything that misbehaves.

## Android
* Is it on in accessibility services?  This is the master switch to keep it running, and the way it tricks Android into not killing it.
* Enable developer mode (Settingss -> About -> Software information -> more - > click build number seven times).  Go back to main settings screen, and now there is a developer options at the bottom.  Go into there.  See "running services".  Is Aware running, and has it been running since the last startup?
* Get an Android error log.  This is done by turning on USB debugging and using the `adb` tool.  You can find instructions on the internet  Reproduce the problem, and see if the log says anything.
* The raw databases can be seen by using 
* The admins can help with all of these steps, they aren't hard but they aren't obvious, and they have a lot of experience debugging the app!

## iOS
* The app needs to stay running in the background, meaning you can't kill it from the recent apps tabs.  This is just the way iOS works - if it is removed from there, app is gone.

# References
* Aware project: http://www.awareframework.com/
  * Upstream code is linked there.
* The Koota android aware-client repo:  https://github.com/CxAalto/aware-client
