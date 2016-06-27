# Android app instructions

**This must be done on the dev server** for now, dev.koota.zgib.net.

1. Install the Aware Framework android app from the Google Play store.
2. Give it the required permissions (TODO: does it work without giving it permissions?)
3. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code.  You have to tap on the screen to make it register.
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
     * Configure the MQTT server.  This is optional for now.  server=`aware.koota.zgib.net` (note: must be same as https server), username=$public_id, password=$secret_id.  All others can be kept as default (keep alive=600, mqtt QoS=2, connection protocol=ssl)
5. Enable some probes.
6. Wait and see if any data is sent.

# iOS
Note: the iOS client does not currently work with our server, 

1. Application name in store: Aware Client iOS
2. You will be asked to install the client certificate.  It is currently self-signed, so will say that it is untrusted.
3. ???

# TODO
Our server:

* Set up experience sampling.

Aware clients:
* (d) Verify certificate checksum when first getting it - add sha256 to the QRcode.
* (d) Show but don't allow edits to configuration when it is locked.
* (d) Android app does not run on tablets. (requires back-facing camera)
* Too much data is sent at once: split the data if needed, client or server side.
  * Currently a problem for Light Probe and accelerometer.  What other probes does it happen for?
* (d) does AWARE ping oulu server always, regardless of settings (aware-core/src/main/java/com/aware/Aware.java, line 303)
* (d) Can config turn **off** sensors that were on before?
* aware-core/src/main/java/com/aware/utils/WebserviceHelper.java line 288
  * This deletes data after it is uploaded.  Does it delete if the POST failed?
* (d) How to delete the /sdcard/AWARE folder when app uninstalled?
  * In general, things should be reset back to the previous state once app is uninstalled.
  * Could we change to use /sdcard/data/Android/com.aware.phone/ for the databases, if some option is set?
* (d) Upload notifications do not remove themselves.  aware-core/src/main/java/com/aware/utils/WebserviceHelper.java line 64 for the method that starts them.
  * Maybe they do remove themselves if upload is successful.  When sync notifications do not go away, does the app crash or stop uploading?
* (d) Customize notification text to show the study name, if available.
* (d) Can the remote configuration change the upload frequency when subject is in a study?
* (d) When you enter config URL, you must exit the app and restart before the UI gets updated with all the remote configuration values.
* On RKD's device, after light is uploaded, the app stops uploading and notification stays active indefinitely.  Why is this?  RKD hasn't found any tracebacks in logs yet.
* aware-core/src/main/java/com/aware/utils/WebserviceHelper.java lines 288
  * This is the condition for cleaning local databases.  Should this be `or`, instead of `and` ?
* General: it doesn't long-term sync.  This point collects info on that.
  * rkd: When first linked, it synced to battery_charges/latest, after deactivating study and reactiviting (cycling check boxes), it goes all the way to esms/latest and has notification.
* Why do MQTT connections seem sporadic?  (some devices always connect, some do not.)
* Bluetooth beacons
* Pluggable/configurable hash algorithms
* Add step counter probe
* When the AWARE Android app was updated via Google Play, it lost all configuration settings.
* Android: if AWARE is force-stopped, then it is no longer an accessibility service.

Probes that are needed/changed:
* ESM.
* Ambient noise plugin.

Done:

* clearing app data, or even completely uninstalling the app, does not 
  * solution: remove sdcard `AWARE/` folder.
* the first POST sometimes causes things to crash.  I think this may be somehow related to SSL cert verification.  It uses the same cert for https and MQTT.
* Can we make it so that people in a study can edit their settings?
  * yes, set study_id="" (null string) and then data can be sent but config is not updated.
* Locking remote config so it can't be changed.
  * soft-locking: set suggestions, allow to be overridden  (this is done when study_id="")
  * hard locking: display active things clearly and why it is set this way.  (this is done when study_id="$int", but then the user can not see the settings.)
* Would a persistent notification help on Android?  What about wake locks?
* (not done, postponed) https://github.com/denzilferreira/aware-client/blob/master/aware-core/src/main/java/com/aware/utils/SSLManager.java#L36
 * This fails if the register URL does not contain `/index.php` right after the hostname.
 * Also get_study_info hardcodes a URL.


# API
```
Get study info.  $study_key is the last segment (last `/` to end) of the config URL.

GET https://api.awareframework.com/index.php/webservice/client_get_study_info/$study_key

response = {"study_name":"Test study","study_description":"Testing of AWARE API","researcher_first":"$firstname","researcher_last":"$name","researcher_contact":"$email"}


================
Get config.  This is what comes from the QR code or what is entered manually as AWARE study.

POST https://api.awareframeworkbservice/index.php/webservice/index/$study_id/$study_key
body = b'device_id=$device_uid'

body (is actually compacted) =
[{"sensors":[{"setting":"status_mqtt","value":"true"},
{"setting":"mqtt_server","value":"api.awareframework.com"},
{"setting":"mqtt_port","value":"8883"},
{"setting":"mqtt_keep_alive","value":"600"},
{"setting":"mqtt_qos","value":"2"},
{"setting":"status_esm","value":"true"},
{"setting":"mqtt_username","value":"$device_uuid"},
{"setting":"mqtt_password","value":"$password"},
{"setting":"study_id","value":"$study_id"},
{"setting":"study_start","value":"1465849409281"},
{"setting":"webservice_server","value":"https:\/\/api.awareframework.com\/index.php\/webservice\/index\/$study_id\/$study_key"},
{"setting":"status_webservice","value":"true"}]}] 

If len(study_id) > 0, then user modification is not allowed.

============
Below is API for sending data.  First `/create_table` is called, then `/latest`, then (if there is new data since the timestamp in /latest) `/insert`.  These three are all called on every sync.

POST https://api.awareframework.com/index.php/webservice/index/$study_id/$study_key/aware_device/create_table
body = fields=_id%20integer%20primary%20key%20autoincrement%2Ctimestamp%20real%20default%200%2Cdevice_id%20text%20default%20''%2Cboard%20text%20default%20''%2Cbrand%20text%20default%20''%2Cdevice%20text%20default%20''%2Cbuild_id%20text%20default%20''%2Chardware%20text%20default%20''%2Cmanufacturer%20text%20default%20''%2Cmodel%20text%20default%20''%2Cproduct%20text%20default%20''%2Cserial%20text%20default%20''%2Crelease%20text%20default%20''%2Crelease_type%20text%20default%20''%2Csdk%20integer%20default%200%2Clabel%20text%20default%20''%2CUNIQUE%20(timestamp%2Cdevice_id)&device_id=$device_uid

body = 
CREATE TABLE IF NOT EXISTS `aware_device` (`_id` int primary key auto_increment, `timestamp` double default 0, `device_id` varchar(150) default '', `board` text default '', `brand` text default '', `device` text default '', `build_id` text default '', `hardware` text default '', `manufacturer` text default '', `model` text default '', `product` text default '', `serial` text default '', `release` text default '', `release_type` text default '', `sdk` int default 0, `label` text default '', UNIQUE (timestamp,device_id))

At this point the study options appear on the dashboard.  If this method is run again with same arguments, it returns null body.  The body is not used in the AWARE clients.

===============
POST https://api.awareframework.com/index.php/webservice/index/$study_id/$study_key/aware_device/latest
body = device_id=$device_uid

response = []

===============
Example of sending data:

POST https://api.awareframework.com/index.php/bservice/index/$study_id/$study_key/screen/insert
body = "data=$urlencoded_json&device_id=%device_uuid"

response = ""  (null body)

=============
Then doing /latest on same table:

POST  https://api.awareframework.com/index.php/webservice/index/$study_id/$study_key/screen/latest
body = 'device_id=$device_uuid'

response = [{"timestamp":"1465850014988"}]


```
