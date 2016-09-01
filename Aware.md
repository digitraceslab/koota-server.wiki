# Android app instructions

**This must be done on the dev server** for now, dev.koota.zgib.net.

1. Install the Aware Framework android app from the Google Play store.
2. Give it the required permissions. Go to the phone settings and look for the accessibility options. Under the "accessibility" look for "AWARE" and click on this name. Turn on this option and click ok on the window that is prompted. Go back to the AWARE app.
3. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code.  You have to tap on the screen to make it register. After the QR scan has been read, a window is prompted about the Study Information, click "Sign up!".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
     * Configure the MQTT server.  This is optional for now.  server=`aware.koota.zgib.net` (note: must be same as https server), username=$public_id, password=$secret_id.  All others can be kept as default (keep alive=600, mqtt QoS=2, connection protocol=ssl)
5. Enable some probes.
6. Click the manual upload button in the app and check that data is sent to the server. 

# iOS

1. Install the AWARE app in the phone. Application name in store: Aware Client iOS
2. Open the AWARE app and click "Allow" on the notifications that are prompted. 
3. Go to the main settings of the phone and search for "Background App Refresh", then make sure that this option is turned on, and that the Aware App is also turned on. 
4. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code. Tap on "tap to join study" at the bottom of the screen to join the study. After the QR scan has been read, a window is prompted about the Study Information, click "Join".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
     * Configure the MQTT server.  This is optional for now.  server=`aware.koota.zgib.net` (note: must be same as https server), username=$public_id, password=$secret_id.  All others can be kept as default (keep alive=600, mqtt QoS=2, connection protocol=ssl)
5. Enable some probes.
6. Click the manual upload button in the app and check that data is sent to the server. 
