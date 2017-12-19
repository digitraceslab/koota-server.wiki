This lists the basic features of the Koota system, both our own software and software which we interface with.  Many people have contributed to all the different parts of this system.  This lists what is currently possible and some future plans.

# Server

| Feature | Status | Notes
|---|---|---|
| User registration | done |
| User joining groups | done | via invite code, can be anonymous.  Users can also be put directly into groups.
| User device management | done | 
| Multiple devices per user | done | Device classes: primary, secondary, test, other
| Study subject | done | Users can be subjects of zero, one, or multiple studies
| Study researchers | done | Users can be researchers of one or more studies
| Anonymous studies | done | Subjects can be anonymous from researchers, including even the knowledge of being in a study or not
| Researchers manage subjects | done | Add subjects, or adjust subject's device settings
| Fine-grained permission system | done | Levels: server admin, study admin, study manager, study researcher, user
| Raw data storage | done | Raw data storage important for scalability
| Two-factor authentication | done | Study data download can require 2-factor authentication
| Review by CS-IT | done | CSIT has reviewed framework for basic best practices
| Review by RIS | done | Framework discussed with Research and Innovation Services (legal) to ensure privacy laws satisfied
| Data download | done | data can be extracted via csv or JSON.  Other formats are possible and easy to add
| Scalable data download | done | Data streamed so that large datasets can be retrieved
| Fine-grained anonymization | done | Data protected by processing through arbitrary converter functions before data extracted.
| timestamp anonymization | possible | possibility to apply arbitrary functions to timestamps to anonymize.
| Advanced analytics | out of scope | Not a current goal of this system, analysis is done after data exporting.



# AWARE (android)
AWARE is our current Android app.  It is produced by researchers at the University of Oulu, with modifications by us.  Where possible, we send modifications to upstream and keep in sync, however we need to maintain our own branch in order to ensure data security.  These days, all of our important changes are also upstream, assuming the (live branch is up to date with development).  Most features are from them.  https://awareframework.com, https://github.com/denzilferreira/aware-client

| Feature | status | notes |
|---|---|---|
| Available in play store | queued | Most of our changes now available upstream, which is in play store
| Upstream app compatibility | done | Existing app in play store can also be linked
| Manual installation | done | can be installed by downloading .apk file
| Linking to server | done | By QR code or copying URL
| Server configuration | done | Studies set default sensors on/off and do any other configuration.
| Independent use | done | User can install and adjust data collected themselves, view on server
| Study use | done | User can install and link to study, no changes allowed
| Long-term backgrounding | mostly works | Latest Aware has improved this
| No third-party analytics | upstream | Now optional in upstream
| Efficient upload API | upstream | Removing unnecessary (for us) communication server
| Data removal when app uninstalled | done | When app is uninstalled, all data can be removed (may need configuration)
| Periodic configuration updating | upstream | Client periodically updates its own configuration
| ESMs | upstream | See the ESMs section. |

For list of sensors from upstream, see http://www.awareframework.com/sensors/.  The list is copied here for convenience.

| Sensor | status | notes |
|---|---|---|
Sensor thresholds | done | Our contribution, reduces amount of data by applying thresholds to high-frequency sensors, such as accelerometer.
Accelerometer | upstream | 
Application usage | upstream
Barometer | upstream
Battery | upstream
Bluetooth | upstream | nearby bluetooth devices found in scans
Communication | upstream | calls, texts (duration, alter)
Communication number hashing | done | Allows matching of alters to other records.  MD5/SHA1/SHA256/SHA512, device-unique hashing, salting, hash last 6 digits
Gravity | upstream
Gyroscope | upstream
Locations | upstream
Location geofencing | done | Can restrict location data to be collected only within geographic circles or rectangles
Light | upstream | ambient light on device
Linear accelerometer | upstream
Network | upstream | network traffic
Magnetometer | upstream
Processor workload | upstream
Timezone | upstream
Proximity | upstream | distance of objects to front of device
Rotation | upstream
Screen events | upstream | screen turning on/off, locking/unlocking
Temperature | upstream
Telephony | upstream | mobile phone network metadata
Wifi | upstream | Nearby wifi access points



# AWARE (iOS)
The iOS version of Aware, but a completely different code (so the app is fundamentally different).  It is written by a researcher at Keio University.  We have worked on various improvements, but in general can't modify the code much at all.  https://github.com/tetujin/aware-client-ios

| Feature | status | notes |
|---|---|---|
App store installation - upstream | done | Upstream app can be install and linked, but SSL certificate isn't pinned.
Improvements to app | pending | Soon App Store app will be improved with our required changes.
Manual installation | difficult | Manual installation requires jailbreaking or physical cable connection to developer's computer
| Long-term backgrounding | roughly works | Works as long as app not removed from background.  Long-term backgrounding is difficult on iOS (and any mobile device).

| Sensor | status | notes |
|---|---|---|
| Basic sensors | | Basic sensors can be seen here: http://www.awareframework.com/introduction-of-aware-ios-client/.  Note that just because something is listed here does not mean that it has parity with Android.
| Communication | not possible | Records not possible due to iOS security and privacy emphasis



# Purple Robot
This is an Android app created by some people at Northwestern University.  https://tech.cbits.northwestern.edu/purple-robot/

| Feature | status | notes |
|---|---|---|
Linking | done | by entering device ID and configuration URL
Data collection | done | works
Long-term backgrounding | mostly works | Backgrounding via persistent notification.  Different phones have greatly different support for this, and there is not much to do if a phone decides to save power.

List of sensors not included, but there are many.  All the standard Android possibilities, and more high-level data manipulations.



# Funf (Android)
Funf is a framework for Android sensing.  It was used by DTU.  There are not many ready-made apps available for linking.  However, one (old) app in the Play Store, Funf-Journal, is linked, and this can be easily extended to other Funf-based apps.



# Murata Sleep Sensor
This is a wifi sleep sensor by Murata Electronics.  These connect to a wifi network and send physiological (heart rate, breathing rate, bed occupancy) information.

| Feature | status | notes |
|---|---|---|
Linking | done | by entering device-ID to sensor
Data collection | done | requires wifi network
Data collected | | heart rate, heart rate variability, respiration rate, signal strength, bed occupancy, inter-beat time.
Security | done | uses SSL certificate pinning with custom Aalto firmware, the best possible situation
Remote calibration | done |  Can poll for new calibration parameters (note: this communication only is unencrypted by limitation of firmware)



# Surveys / ESM
Koota has support for taking surveys and storing results.

| Feature | status | notes |
|---|---|---|
Defining surveys | done | Python classes define arbitrary surveys and are completely programmable
Recurring surveys | done | Subjects can visit link multiple times to answer questions repeatedly
Notification about surveys | possible | Eventually, we can email or notify subjects to take their surveys
In-app surveys | testing | Aware has some support for experience sampling surveys, but it will require some work to get this working at large scale.
| Aware Android ESM |  testing | Works, configuration is a bit weird, but it can be done.  Scheduled times or random times. |
| Aware iOS ESM | unknown | Didn't have support a year ago, not sure the current status. Recommend way involved own programming. |



# Other sites (Social media)
Many sites provide a public API for data harvesting.  A user links their account via Oauth, which authorizes our server to collect data on behalf of that user.  The data which can be collected varies greatly by site, as does the ability of us to use that data for research.  Some data requires extra permissions which may be provided for consumer sites, but not for research-oriented uses.

| Feature | status | notes |
|---|---|---|
Linking by Oauth | done, standard | By redirection to main site, we never see usernames or passwords
Data collection | done | scripts which harvest data and store it per-user.  Scripts can be adjusted per-study.
Automatic data collection | pending |  Data collection script is not yet automated: this should be done per-study.  We can eventually define standard parameters.

| Site | status | notes |
|---|---|---|
Facebook | done | Can link and collect basic profile information and social network among people who have linked.  Extra data could be collected with extra permissions from Facebook, but it is difficult to get that for research.
Twitter | done | Entire API is usable by anyone, but users must carefully check the terms of service
Instagram | done, not usable | We can link, however to for large-scale research we need extra Instagram permissions, which seems unlikely for researcher purposes
| Google/gmail | possible | Open API | 
Other sites |  | Other sites are possible and relatively straightforward if a suitable API exists.



# Manual data upload
We have a script which can manually upload data to be associated with user accounts.  Our server can then handle anonymization, authorization, linking, and data conversion.

| Feature | status | notes |
|---|---|---|
upload.py | done | Uploads single files of data to a device-id
