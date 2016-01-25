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

You should try different things and see what works best.  It is unknown how multiple people in a bed will affect things.  Someone should try different positionings to see what signals it can detect.

# Configuration
1) Before proceeding, open this page and the koota device page in browsers.  You won't have internet during configuration!

2) To configure the device, first take off the magnetic backplate and plug it in.  You will see a wifi network `muRata_CFG_xxxxxx`.  Connect to this network with a password of (ask for it).

3) Go to http://192.168.253.1/ in a browser (open in a new tab!)

4) Calibration ("Bed sensor settings")
  * Empty bed calibration - click start, wait one minute.
  * Occupied bed calibration - subject enters bed, click start, wait one minute.
  * TODO: when does calibration need to be repeated?  Does it need recalibration after it has been unplugged for a while?  Also, it works OK even if not calibrated.

5) Network settings
  * Find your wifi network in the bottom list.  Click and enter your password to connect (Note that it doesn't check that the password was correct, so double check)
  * You won't know if the connection was successful until after you reboot.  So, if you don't see data appearing, come back here.

6) Communication settings
  * Cloud mode
  * URL: `http` mode, `nossl.koota.zgib.net`.  TODO: I haven't gotten SSL to work yet.  Maybe we need the server certificates signed by a more important authority.
  * All of these fields don't matter and can be anything (such as "x"), except
  * Node ID: The `device_id` from the koota server - you left the tab open to copy and paste, right?
  * User: Do not use anything real, since it may be stored in the web server log.  For that matter, all fields should be something anonymous. 
  * Report/Timestamp reset multiplier: It doesn't matter too much, I leave it at 60/360, which sends data every 60 seconds and fetches the time every 60*360 seconds.  Greatest  report time is every 90 seconds, so the change isn't that much.
  * Apply

7) System info
  * Make sure that the magnetic plate is attached, then click "reboot to complete configuration"

8) Check
  * Connect to your normal internet again.
  * Wait about one minute, then check that data is appearing in your device page.  If not, go back to step 2 and check everything (except calibration).

# Local mode

If you want, you can test the device in local mode, which allows it to communicate with an Android app on your local network.    Go through the configuration, and set it to "Local mode" in Communication settings.  Install the android app (TODO: provide it or provide link to it), and see what you can see.


