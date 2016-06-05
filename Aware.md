# Android app instructions

1. Install the Aware android app (from the site, not in Google Play).  http://www.awareframework.com/
2. Give it the required permissions
3. The QR scanning does not work.  Go to the bottom and enter the URL from the config into the device study: `http://aware.koota.zgib.net/aware/register/device_secret_id/`
4. configure MQTT server

# TODO
* the first POST sometimes causes things to crash.  I think this may be somehow related to SSL cert verification.  It uses the same cert for https and MQTT.
* 