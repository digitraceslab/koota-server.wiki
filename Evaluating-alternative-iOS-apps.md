# Nervousnet

Implements some sensors and it's own data gathering procedure. Provides (or claims to provide) P2P data sharing features to clients which is definitely something we don't need.

Code is being re-written in Swift 2 so there should be hiccups since it has not been deployed like older version. 

## Sensors

* [Battery information](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/BatteryController.swift)
* [Location information](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/GPSController.swift)
* [Visible Beacon](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/BeaconController.swift)
* [Gyroscope](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/GyroscopeController.swift), [Acclerometer](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/LAEController.swift) and [Magnetometer](https://github.com/nervousnet/nervousnet-iOS/blob/master/nervous/Controllers/MagnetometerController.swift)

## Deployment:

They are using Test Flight for testing among real users as appears by their beta invite mailing list name (nervousnet-ios-testflight-users).

The older version is [on App Store](https://itunes.apple.com/us/app/nervousnet/id1000599804?mt=8), so there is hope!