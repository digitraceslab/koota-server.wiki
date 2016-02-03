Configuration information for the Murata BSN

[Info from Murata](http://www.murata.com/en-us/products/sensor/accel/sca10h_11h).  We will use the [sca11h](http://www.murata.com/en-us/products/sensor/accel/sca10h_11h/sca11h) in particular.  See these links for what data the sensor should output and technical documentation.

# Background
This node plugs into mains power, connects to your wifi, and uploads data.  It has a magnetic backplate which can be magnetically attached to a metal frame, screwed in, or hold onto a sheet.  If the device starts with the backplate off, it boots into configuration mode, otherwise it starts in operational mode.

# Positioning
The device has a picture of a person on it.  It should align with the way the person is actually sleeping.  The sensor operates by detecting very small movements of the bed, so this should be considered when placing it.  It could be
* Attached anywhere to the bed frame, if it is lightweight and not heavily anchored to the ground
* Attached to the bed frame, close to the person
* Placed under a mattress, close to the person
* It is even sensitive enough that it can be placed on top of the bed near the person - however, this is not very practical since it will end up being moved.
* Magnetically attached to bedsheets.

You should try different things and see what works best.  It is unknown how multiple people in a bed will affect things.  Someone should try different positioning to see what signals it can detect.

The best way to test this is with the Android app.  You can use it it to check the signal strength - basically the magnitude of movements.  It will be non-zero even when the bed is empty.  You want it noticeably higher when there is someone in bed and not moving than when the bed is empty.  When you calibrate the sensor, you want to be as motionless as possible, so that the "occupied" signal strength is the minimum value possible (so that you are sure to be above this when sleeping)



# Configuration
0) If your particular device's firmware has not been upgraded, do that first.  Download the file before proceeding (a link will be provided to you, sha256sum=`eb7fb685e1b928a8314cfe65d9c801f429a42384e474f352eb72c37a3648c501`).

1) Before proceeding, open this page and the koota device page in browsers.  You won't have internet during configuration!

2) To configure the device, first take off the magnetic backplate and plug it in.  You will see a wifi network `muRata_CFG_xxxxxx`.  Connect to this network with a password of (ask for it).

3) Go to http://192.168.253.1/ in a browser (open in a new tab!)

3.5) (If you need to upgrade firmware).  Go to the system info page (the last one), go to management, and you will find a way to upload the new firmware via your web browser.  You are updating BSN firmware, *not* BCG firmware.  Make sure that your network connection is good, and you won't lose power or connectivity during the upgrade.  Upload the file, wait, then go back to the beginning of these instructions after the upgrade is done.

4) Calibration ("Bed sensor settings")  (TODO: recommend calibration be done at the end now)
  * Empty bed calibration - click start, wait one minute.
  * Occupied bed calibration - subject enters bed, click start, wait one minute.
  * TODO: when does calibration need to be repeated?  Does it need recalibration after it has been unplugged for a while?  Also, it works OK even if not calibrated.

5) Network settings
  * Find your wifi network in the bottom list.  Click and enter your password to connect (Note that it doesn't check that the password was correct, so double check)
  * You won't know if the connection was successful until after you reboot.  So, if you don't see data appearing, come back here.

6) Communication settings
  * Cloud mode
  * URL: `https` mode, `ss1.koota.zgib.net` (Note that is SS1, not SSL).
  * All of these fields don't matter and can be anything (such as "x"), except
  * Node ID: The `device_id` from the koota server - you left the tab open to copy and paste, right?
  * User: Do not use anything real, since it may be stored in the web server log.  For that matter, all fields should be something anonymous. 
  * Report/Timestamp reset multiplier: It doesn't matter too much, I leave it at 60/360, which sends data every 60 seconds and fetches the time every 60*360s=6h.
  * Apply

7) System info
  * Make sure that the magnetic plate is attached, then click "reboot to complete configuration"

8) Check
  * Connect to your normal internet again.
  * Wait about one minute, then check that data is appearing in your device page.  If not, go back to step 2 and check everything (except calibration).

9) Calibrate (if not already done, or if position changes)
   * You can use the same android app as described under "local mode" to connect to the sensor and begin a calibration without going through the configuration process above.  This should be done when the position of the device changes.
   * Also, it is worth checking the signal strength.  The android app (on the settings page) lists the current signal strength (the amount of movement it is detecting).  If this number is not notably higher when the bed is occupied (compared to when it is not occupied), then the sensor should be repositioned and re-calibrated.


# Local mode and Android app.

If you want, you can communicate with the device with an Android app.  This app is just for demo purposes, and not a finished product, but is still quite useful for testing.  This allows you to see real time data and perform calibrations.  If you don't want to configure your sensor for sending data over the network, you can put it in "local mode" and still use the app.  The android app can be found at URL provided to you (sha256sum: `a72cfae79c3aaedc0182db41e362068776c47913b32b908338d3ef5a46cf21b7`)  Once you start the app, scan for sensors, and play around with it.

Note that for the sensor to be found, your wifi network has to allow client-to-client communication and IP broadcast packets.  Most consumer networks should do this, but institutional wifi networks may not (and also, it seems some phones' tethering modes doesn't work).


