# Nervousnet - [nervousnet/nervousnet-iOS](https://github.com/nervousnet/nervousnet-iOS)

Implements some sensors and it's own data gathering procedure. Provides (or claims to provide) P2P data sharing features to clients which is definitely something we don't need. I couldn't see the code for these features though.

Code is being re-written in Swift 2 so there should be hiccups since it has not been deployed like older version. 

## Sensors

* [Battery information](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/BatteryController.swift)
* [Location information](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/GPSController.swift)
* [Visible Beacon](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/BeaconController.swift)
* [Gyroscope](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/GyroscopeController.swift), [Acclerometer](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/LAEController.swift) and [Magnetometer](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/MagnetometerController.swift)

## Configuration:

Data gathering and sharing configuration is controlled by user inside application.

## Deployment:

They are using Test Flight for testing among real users as appears by their beta invite mailing list name (nervousnet-ios-testflight-users).

The older version is [on App Store](https://itunes.apple.com/us/app/nervousnet/id1000599804?mt=8), so there is hope!

# Open Sensing - [OpenSensing/ios-opensensing](https://github.com/OpenSensing/ios-opensensing)

Collector iOS application and sensor library (separate directories on same repository), uploading to HTTP endpoint. Project is a thesis work for a master's student at DTU.

## Sensors (called probes)

* [Motion](https://github.com/OpenSensing/ios-opensensing/blob/master/OpenSense/OpenSense/Probes/OSMotionProbe.m) Gyroscope, Accelerometer and Magnetometer.
* [Step Counter](https://github.com/OpenSensing/ios-opensensing/blob/master/OpenSense/OpenSense/Probes/OSActivityManagerProbe.m) using [CoreMotion](https://developer.apple.com/library/ios/documentation/CoreMotion/Reference/CoreMotion_Reference/) API.
* [Positioning](https://github.com/OpenSensing/ios-opensensing/blob/master/OpenSense/OpenSense/Probes/OSPositioningProbe.m) for significant changes in location.
* [Battery Information](https://github.com/OpenSensing/ios-opensensing/blob/master/OpenSense/OpenSense/Probes/OSBatteryProbe.m)
* [Device Information](https://github.com/OpenSensing/ios-opensensing/blob/master/OpenSense/OpenSense/Probes/OSDeviceInfoProbe.m)
* [Proximity Sensor](https://github.com/OpenSensing/ios-opensensing/blob/master/OpenSense/OpenSense/Probes/OSProximityProbe.m) proximity to device screen.

## Configuration
Fetches configuration from endpoint specified. Configuration is formatted as similar to [this JSON file](https://github.com/OpenSensing/ios-opensensing/blob/master/Server/config.json)

## Deployment

No specific mention of deployment or distribution methods in the documentation.

# AWARE Framework

More or less similar to how we did things in iOS part, but well written and covering more sensors. Data upload scheme is different but seems to be well thought.

## Sensors

A list of sensors and notes for each one is available [on its wiki](https://github.com/tetujin/aware-client-ios/wiki#supported-sensors-and-platform) or [this web page](http://www.awareframework.com/introduction-of-aware-ios-client/).

Bonus: Can remotely ask participants to fill pretty complex [questionnaires](http://www.awareframework.com/development-esms-on-aware-client-ios/). The joining system is similar to ours and uses QR codes.

## Configuration

We have to dig deeper in the server code to see [what is going on under the hood](http://www.awareframework.com/run-a-study-with-aware/) or we can just use their server and flush data to our own every now and then.

## Deployment

Small amount of code needed for a [[DeployGate|Evaluating DeployGate]] distribution is already included in the codebase.