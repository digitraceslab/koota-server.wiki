Please go to settings and set these properties:

* Probes configuration: Enable probes: on, then go through and manually disable every probe, then turn on these:
  * Hardware sensor probes: Location (frequency: 30 min), Step counter.
  * Device Info&Config: Battery probe, Screen Probe, Device in Use.
  * External device probes: Wifi Probe (sampling frequency: every 5 min)
  * You may experiment with any other probes you would like, but consider battery usage.
* User ID: anything, not used
* General data upload settings
  * Accept all SSL certificates: false
  * HTTP upload endpoint: As listed in the server page, `https://data.koota.zgib.net/post/purple/$device_id`
  * Only use wifi connection: true
* JSON uploader settings ==> Enable JSON uploader: on
* User identifier: something random, it is not used
* Configuration URL: blank
* Refresh interval: Never
