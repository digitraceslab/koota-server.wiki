# Android app instructions

1. Install the Aware android app (from the site, not in Google Play).  http://www.awareframework.com/
2. Give it the required permissions
3. The QR scanning does not work.  Go to the bottom and enter the URL from the config into the device study: `http://aware.koota.zgib.net/aware/register/device_secret_id/`.  Note that it is http, not https, and it is .zgib.net.
4. configure MQTT server:  server=`aware.koota.zgib.net` (note: must be same as https server), all others default (username=anything, password=anything, keep alive=600, mqtt QoS=2, connection protocol=ssl)

# TODO
* the first POST sometimes causes things to crash.  I think this may be somehow related to SSL cert verification.  It uses the same cert for https and MQTT.
* https://github.com/denzilferreira/aware-client/blob/master/aware-core/src/main/java/com/aware/utils/SSLManager.java#L36
 * This fails if the register URL does not contain `/index.php` right after the hostname.