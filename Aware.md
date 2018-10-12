AWARE is an app which collects information form smartphones.  There is both an iOS and Android version, though they are quite different.  The information the apps collect is configurable.  If you are not a part of a research study, you need to configure most of the settings (but some basic things are pre-configured).  If you are part of a study, then it can configure many more things for you.  Either way, you can always see what data is currently being collected.

# Android app instructions

## Installation

There are two options:
* ~~Install the app "Aware Framework" from the Google Play store.  However, there may be random upstream changes that we don't want.~~  NOTE: currently not available
* Install our own version: https://koota.cs.aalto.fi/a/niima.apk .  Since this is not in the Google Play store, it won't be updated on your phone automatically.  However, we know that each version is suitable for us.

## Linking

1. On Koota, create a new device with type "Aware device".
1. Start the app.
2. Give it the required permissions.
   * (a) Open the app, and you should see a notification pop up saying "enable AWARE in accessibility settings".  Click on that and enable Aware.  This will be checked each time you open the app.  (b) Recent versions should also ask you to turn off battery usage optimization.  If it doesn't prompt you for these two things, see the troubleshooting sections at the bottom of this page. (c) It will request other regular Android permissions.
   * *If that doesn't work:* If you need to do these manually: (a) Go to the phone settings and look for the accessibility options. Under the "accessibility" look for "AWARE" and click on this name. Turn on this option and click ok on the window that is prompted.  (b) Turn off battery usage optimization for Aware: Settings -> Battery -> (top menu) Battery Optimization.  Do you see "Aware - not optimized"?  If not, then select "All Apps", find Aware, switch to "Don't optimize".  (c) shouldn't be necessary manually.
3. Configure with QR code: The QR scanning does not work all the time, but try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code.  You have to tap on the screen to make it register. After the QR scan has been read, a window is prompted about the Study Information, click "Sign up!".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://aware.koota.zgib.net/index.php/aware/v1/$device_secret_id/`.  Note that it is `.zgib.net`.
5. Check that you have joined a study from the "AWARE study" settings. It is below the list of sensors.  Note that Aware's concept of studies is completely separate from Koota's concept of studies.  In Aware, "study" just means "sending it to a server"
6. Enable some sensors.  If you are part of a group on Koota, this *might* be done automatically or you *might* be unable to disable some sensors, depending on what that group has configured.  You are never in any groups by default.
  * Recommendations: always "enforce the frequency" of any sensor where that is an option.  Also turn the sampling frequency down to 1s wherever you feel it is appropriate.  Too much data is bad for battery life, which is bad for keeping things running!
7. Click the manual upload button in the app and check that some data is sent to the server.
8. If all of the above works, then great.  It should be configured.
9. You can now go and adjust the sensors, turning them on and off as you would like

## Uninstallation
* You can just uninstall the app, and all data collection will stop.
* Some data will remain on the phone storage.  You can remove it this way: Settings -> Storage&USB -> Other -> Explore.  Click-and-hold on the AWARE folder, and delete it.

# iOS

Note: these instructions may not be correct, because we have not tested iOS very much!

1. Install the AWARE app in the phone. Application name in store: "Aware Client"
1. On the server, create a device of type "Aware device (iOS)"
2. Open the AWARE app and click "Allow" on the notifications that are prompted. 
3. Go to the main settings of the phone and search for "Background App Refresh", then make sure that this option is turned on, and that the Aware App is also turned on. 
4. Configure with QR code: The QR scanning does not work all the time.  Try it first:
   * Click the QR button at the very top menu bar.  Scan the QR code. Tap on "tap to join study" at the bottom of the screen to join the study. After the QR scan has been read, a window is prompted about the Study Information, click "Join".
   * Manual configuration: If there are any problems, use these steps instead.
     * Go to the bottom and enter the URL from the config into the device study: `https://data.koota.cs.aalto.fi/index.php/aware/v1/$device_secret_id/`.
5. Check that you have joined a study from "AWARE study". It is below the list of sensors.
6. If you are part of a study, everything is set automatically.
   * Enable some sensors.  If you are part of a study, this is done automatically, and if required it is locked and you can't change it.
6. See "troubleshooting" below for note about uploading while charging/uploading over wifi.
7. Click the manual upload button in the app and check that data is sent to the server.

# Data notes

Aware sensor information is available from the Aware site: http://www.awareframework.com/sensors/.  Note that those pages have a lot of irrelevant information, and our data is usually processed a bit more than what is seen there.

Aware uploads data in packets.  Each packet may contain many observations, and our converters split packets into one row per observation.  The way Aware is designed, one upload (packet) is only for one sensor

Special notes:
* `AwareUploads`: This is a simple meta converter that outputs (**time**, **table**='sensor name', **len_data**='bytes of JSON data')
* `AwareTimestamps`: A simple meta converter that lets you identify times of *all* packets.  Outputs (**time**, **packet_time**="when it was uploaded", **table**="sensor name")
* `AwareTableData`: A meta converter that outputs raw packet data, but adds a column that identifies the sensor.  Outputs (**time**, **table**="sensor name", **data**="raw string of JSON data upload")
* `AwarePacketTimeRange`: A meta converter that gives a packet-centric view.  Outputs (**packet_time**="time of upload", **table**="sensor name", **start_time**="time of first observation in the packet", **end_time**="time of last observation in the packet", **n_rows**="number of observations in the packet", **packet_size**="number of bytes in the raw data", **rows_per_s**="number of observations per second").
* `AwareDataSize`: A meta converter that shows total bytes of each sensor over the last time period.
* `AwareESM`: Converts ESMs (instant app surveys).  Outputs (**time**="when the question was answered", **time_asked**="when the question was asked", **user_answer**="the answer the user gave", **type**="integer type, from AwareESM list", **title**="Title of ESM", **instructions**="instructions of ESM", **submit**="submit button text", **notification_timeout**="???")
* `AwareLocationDayOld`: (old, doesn't work well) This converter takes one-day chunks of data and does some processing, for cases where we can't give raw location data.  The columns are:  **day**="Day which is being analyzed, format YYYY-MM-DD", **totdist**="total distance traveled during the day, meters", locstd="radius of gyration (standard deviation of location throughout the day), meters", **n_bins**="Number of 10-minute intervals with data, including things", **n_bins_nonnan**="number of these 10-minute intervals with data", **transtime**="does not work (was supposed to be amount of time you are moving between clusters)", **numclust**="does not work (number of clusters determined with a k-means algorithm, in other words the number of locations they visited.  Number of clusters increased until maximum radius is 500m.  But maximum number of clusters is 20.  This measure may not be accurate)",  **entropy**="does not work (was supposed to be p*log(p) of all the cluster memberships", **normentropy**="does not work either"
* `AwareLocationDay`: This converter takes one-day chunks of data and does some processing, for cases where we can't give raw location data.  A day goes from 04:00 one day to 04:00 the next day.  The columns are: 
  * **day**="the starting day, 
  * **n_points**="the number of raw datapoints"
  * **n_bins_nonnan**="the number of 10-minute intervals which have any points"
  * **n_bins_paired**="the number of bins that also have data right after them"
  * **ts_min**="First timestamp of any data point of the day (unixtime seconds)"
  * **ts_max**="Last timestamp of any data point of the day (unixtime seconds)"  (subtracting these two gives the range of data covered which can be contrasted with the next item)
  * **ts_std**="standard deviation of all timestamps (seconds)".  Note that standard deviations of timestamps doesn't actually make that much sense, but combined with the range of timestamps can give you an idea of how spread out through the day the data points are.
  * **totdist**="Total distance covered throughout the day, looking at only the binned averages.  If there are large gaps in data, pretend those gaps don't exist and find the distances anyway (meters)"
  * **totdist_raw**="Total distance considering every data point (not binned).  Probably larger than totdist, more affected by random fluctuations (meters)"
  * **locstd**="Radius of gyration of locations, after the binning (meters)"
  * **radius_mean**="This isn't exactly a radius, but the longest distance between any point an the mean location (both mean location and other points after binning).  This measure may not make the most sense, but can be compared to locstd".
  * **diameter**="Not implemented, always nan"
  * **n_bins_moving**="Number of bins which are considered to be moving.  Each bin is compared to the one after to determine an average speed, and n_bins_moving is the number of bins above some threshold"
  * **n_bins_moving_speed**="Number of bins which are moving, using the self-reported speed from Aware.  Probably more accurate than the previous"
  * **n_points_moving_speed**="Number of data points (non-binned) which are have a speed above the speed threshold."
* All other converters are simple maps to the values which you find in the Aware Framework sensors list (see the link above).

You can find source code of all converters [here](https://github.com/CxAalto/koota-server/blob/master/kdata/converter.py).

In general, the mobile apps seem simple, but have very complex interactions with the phone operating system.  The data is not just what it says, but can be affected by phone battery, usage, charging, etc.  Be very careful with how you interpret the data.  Also, Android and iOS data may be slightly different in what they mean.



# Troubleshooting
In general, for all of these moblie apps, running in the background is a big problem.  Phones are designed to be very conservative in battery consumption, and that includes killing anything that misbehaves.  First, you should be sure that it is successfully running in the background.

## Android
* Is it on in accessibility services?  This is the master switch to keep it running, and the way it tricks Android into not killing it.  Settings -> Accessibility -> Aware -> On.
* Is battery optimization for the app off?  Settings -> Battery -> (top menu) Battery Optimization.  Do you see "Aware - not optimized"?  If not, then select "All Apps", find Aware, switch to "Don't optimize".
* Enable developer mode (Settings -> About -> Software information -> more - > click build number seven times).  Go back to main settings screen, and now there is a developer options at the bottom.  Go into there.  See "running services".  Is Aware running, and has it been running since the last startup?  This lets us know if the Aware process itself was killed, or if it's somehow just not getting data.
* (advanced) Get an Android error log.  This is done by turning on USB debugging and using the `adb` tool.  You can find instructions on the internet.  Reproduce the problem, and see if the log says anything.
* The raw databases can be seen by using looking at the AWARE folder on the sdcard.
* The admins can help with all of these steps, they aren't hard but they aren't obvious, and they have a lot of experience debugging the app!  Also, every device is different.
* With our server, "Wipe data on upload" must *always* be on.
* It is recommended to "enforce the frequency" on all sensors where it is an option.  Otherwise, there can be so much data from these sensors that it overloads the app, and the OS decides it's had too much time and kills it.
* It is also recommended to not collect more data than you need (mainly, for the sensors that have millisecond options, don't select that unless you need it - try to go to 1s or slower if possible).  Quite basically, the more data you collect, the more processor and battery you need, and the more likely your app is to be killed.  So, carefully consider what you collect.  Things like "screen" use very little processor, but anything that has a continuous signal (physical sensors) is generally much more.  Things like GPS, wifi, bluetooth are a middle ground.
* If your phone is heavily overloaded compared to what its capabilities are, with lots of apps running in the background all the time, it will likely be hard for Aware to keep running in general.  The OS will always be looking for something to stop, and Aware is a good option.  Having fewer things installed and running overall will most likely increase your data quality.

## iOS
* The app needs to stay running in the background, meaning you can't kill it from the recent apps tabs.  This is just the way iOS works - if it is removed from there, app is gone.
* (as of 2018-2-6) If you have "only upload while charging" or "only upload on wifi" ON in advanced settings, and the condition is not fulfilled when you are doing a manual upload, it will say it failed.  If you change these options, you must fully exit the app and remove it from the background apps and restart.

# References
* Aware project: http://www.awareframework.com/
  * Upstream code is linked there.
* The Koota android aware-client repo:  https://github.com/CxAalto/aware-client
