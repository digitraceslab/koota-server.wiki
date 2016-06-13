# Android app instructions

**This must be done on the dev server** for now, dev.koota.zgib.net.

1. Install the Aware Framework android app from the Google Play store.
2. Give it the required permissions (TODO: does it work without giving it permissions?)
3. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code.
   * If there are any problems, use 3.5 instead.
3 Manual configuration
   *   Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
4. Configure the MQTT server.  This is opetional for now
   * server=`aware.koota.zgib.net` (note: must be same as https server), all others default (username=anything, password=anything, keep alive=600, mqtt QoS=2, connection protocol=ssl))
5. Enable some probes.
6. Wait and see if any data is POSTed.

# iOS
1. Application name in store: Aware Client iOS
2. You will be asked to install the client certificate.  It is currently self-signed, so will say that it is untrusted.
3. ???

# TODO
Our end:

* Set up remote config.
* Set up experience sampling.

Aware end:
* https://github.com/denzilferreira/aware-client/blob/master/aware-core/src/main/java/com/aware/utils/SSLManager.java#L36
 * This fails if the register URL does not contain `/index.php` right after the hostname.
* Verify certificate checksum when first getting it - add sha256 to the QRcode.
* Locking remote config so it can't be changed
  * soft-locking: set suggestions, allow to be overridden
  * hard locking: display active things clearly and why it is set this way.
* How long does it take for data to first come in?
* What can cause a device to not send any data after registration?
* Does it crash often?  How often is data missing?
* Android app does not run on tablets
* Would a persistent notification help on Android?  What about wake locks? 
* Too much data is sent at once: split the data if needed, client or server side.
* does AWARE ping oulu server always, regardless of settings (aware-core/src/main/java/com/aware/Aware.java, line 303)

Done:

* clearing app data, or even completely uninstalling the app, does not 
  * solution: remove sdcard `AWARE/` folder.
* the first POST sometimes causes things to crash.  I think this may be somehow related to SSL cert verification.  It uses the same cert for https and MQTT.
