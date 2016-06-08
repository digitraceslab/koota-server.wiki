# Android app instructions

This must be done on the dev server for now, dev.koota.zgib.net.

1. Install the Aware Framework android app from the Google Play store.
2. Give it the required permissions (TODO: does it work without giving it permissions?)
3. The QR scanning does not work.  Go to the bottom and enter the URL from the config into the device study: `http://aware.koota.zgib.net/index.php/aware/register/$device_secret_id/`.  Note that it is http, not https, and it is .zgib.net.
4. Don't do this step (configure MQTT server:  server=`aware.koota.zgib.net` (note: must be same as https server), all others default (username=anything, password=anything, keep alive=600, mqtt QoS=2, connection protocol=ssl))
5. Enable some probes.


# TODO
* the first POST sometimes causes things to crash.  I think this may be somehow related to SSL cert verification.  It uses the same cert for https and MQTT.
* https://github.com/denzilferreira/aware-client/blob/master/aware-core/src/main/java/com/aware/utils/SSLManager.java#L36
 * This fails if the register URL does not contain `/index.php` right after the hostname.
* Verify certificate checksum when first getting it.
* Check remote config + locking so that it can't be overridden.
