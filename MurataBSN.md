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
To configure the device, first take off the magnetic backplate and plug it in.  You will see a wifi network `Murata_CFG_xxxxxx`.  Connect to this network with a password of (ask for it).  Then go to (to be continued)

