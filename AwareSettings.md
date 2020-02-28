Aware can be configured on the server-side, so that settings are sent to the app during a study.  These are set in the "Device Configure" page on Koota (accessible from the device list, the same place where you link the device).  At the bottom of this page, you see an `AwareConfigForm` with an `Extra` box.  These settings are entered into that box.  When you save, make sure that you click the "Save" button on *that box*, not one of the other ones!

Settings are entered in [JSON](https://en.wikipedia.org/wiki/JSON) or [YAML](https://en.wikipedia.org/wiki/YAML) format.  But, the box presents things back as YAML format, which is slightly easier to edit by hand.

Android and iPhone have completely different apps.  In theory, they have the same general behavior, and accept a lot of the same config.  But nothing is guaranteed to be the same until it is tested - it usually works, but be cautious.

## List of settings
The list of sensors and their accepted values can be found in the following lists (you have to do a bit of work to extract useful info from these):

- List of Aware settings [1, always up to date from aware-client](https://github.com/denzilferreira/aware-client/blob/master/aware-core/src/main/java/com/aware/Aware_Preferences.java)
- List of Aware settings [2, shorter from aware-server](https://github.com/denzilferreira/aware-server/blob/master/aware_dashboard.sql#L297)

In addition, documentation and explanation of the different options for ESM questions can be found in the aware framework documentation webpage:
- Aware docs on ESM: http://www.awareframework.com/esm/

## CxAalto-custom settings
* `location_save_all`: if true, save all locations (otherwise, only send data that is different enough).  Note!  You also want `min_location_gps_accuracy=0` and `min_location_network_accuracy=0` or else you will also miss points.  These are not accuracy, but movement threshold!


## Example of different sensors
The sensors can be configured according to the aforementioned lists. To set up a sensor, use the 
``` "setting_name": value ``` syntax like below.  You can configure different sensors by adding a comma.  An example is provided:

```yaml
sensors:
    status_battery: true
    status_screen: true
    status_location_gps: true
    status_location_network: true
```

Once you place something in the field, you can a) verify that it stayed there after you saved (otherwise you clicked the wrong button) and b) that you see the settings reflected in the config at the top of the page ("Your raw config is:"), otherwise you mis-typed something.

## Geofence example
```yaml
sensors:
    location_geofence: "60.166616,24.943245,300 rect,60.168959,24.947429,60.166457,24.952528"
    
```
or, for example, `location_geofence: "60.185222,24.821330,700 rect,60.171101,24.914507,60.160396,24.821774"`

## Basic study config
This is an example of how a basic study configuration would look like. Please note the study configurations below ``` "aware_study":``` 

```yaml
sensors:
    expiration_time: 600
    frequency_accelerometer: 200000
    frequency_applications: 30
    frequency_bluetooth: 300
    frequency_clean_old_data: 4
    frequency_light: 60000000
    frequency_location_gps: 1200
    frequency_location_network: 1200
    frequency_proximity: 60000000
    frequency_webservice: 60
    frequency_wifi: 600
    min_gps_accuracy: 0
    min_network_accuracy: 0
    status_accelerometer: true
    status_applications: true
    status_battery: true
    status_bluetooth: false
    status_calls: true
    status_communication: true
    status_crashes: true
    status_keyboard: false
    status_light: true
    status_location_gps: true
    status_location_network: true
    status_messages: true
    status_notifications: true
    status_proximity: true
    status_screen: true
    status_wifi: true
    unlocked: false
    webservice_wifi_only: true
```

## Example of scheduling ESMs

ESM (experience sampling method) is the concept of presenting questions to subjects throughout the day (though "an ESM" is also used to refer to the qusetions themselves).  For Android, they can be programmed in the Koota server, and then they are sent to the device and asked on a schedule.  Theoretically they work on iPhone, but I am unsure just how to make it work.

The syntax is basically the same as [[Surveys]] - you should read that first, then this.

## Minimal working ESM config

(You can also download a sample from the [koota-server git repository](https://github.com/CxAalto/koota-server/blob/master/kdata/examples/aware_questions.yaml).)

Below is a sample.  This is added directly in the "AwareConfigForm -> Extra" config box, in addition to (parallel to) the `sensors` config you see above.  You can add these one after another.  This asks one question (a "quickanswer", which basically means you click a button with the type of question), and triggers every 600 seconds.  The internal name of the schedule is `test2`.:

```yaml
schedule_test2:
  questions:
  - answers:
    - [a1, Some answer]
    - [a2, Other answer]
    title: This is the title of question 1.
    type: quickanswer
  trigger: {interval: 600}
```

You *must* start the schedule with `schedule_`, and then whatever identifier after it.

You can verify that the schedule appears in the "raw config" above after you run it.  You probably want to write the schedule in a text file, and then transfer it (so that you don't lose it if something goes wrong).

You can use various [online YAML validators](https://codebeautify.org/yaml-validator/) to check your syntax.

## Triggers
Some example triggers:
```yaml
schedule_test2:
  trigger:
    hour: [10, 14, 18, 22] 
```

``yaml
trigger:
  interval:  7200       # every 2 hours (7200 seconds)
```

``yaml
trigger:
  random_intervals:
    N: 24               # 24 times
    min_spacing: 900     # Minimum 15 minutes apart
    start: [10, 0]      # starting at 10:00
    end": [22, 0]       # Ending at 22:00
# If you use random intervals, talk to Richard first
```

## Types of questions





# Old stuff - Everything below this point is old and should not be used (though may still work)

## Example of scheduling ESMs:
ESMs can be scheduled in koota, however they should be in JSON. Please read the aware ESM documentation http://www.awareframework.com/esm/ where you will find the JSON form for each type of question (see ESM in practice section). 
You can ask questions individually (like the first example "How many stars do you feel like answering?" or "schedule_id": "ask_stars" group) or in group (like the "How many stars do you want to answer?" and "answer yes or no randomly." or "schedule_id": "ask_random" example). Note that questions before each ```"type": "broadcast"``` will be asked together. 

In order to set up the number of times and schedules when to ask the questions, you need to name the ```"schedule_id": ``` and configure the ```"trigger": {``` either with specific hours (first example), or with a random interval (second example). Note that for the random interval scheduling, you need to set up the number of questions ```N```, the end and start time in hours and minutes ```"end/start": [HH,MM]```, and the minimum time elapsed between each set of questions ```min```.

```
{
    "schedule_NAME": [
        {
            "package": "com.aware.phone",
            "schedule": {
                "action": {
                    "class": "ACTION_AWARE_QUEUE_ESM",
                    "intent_action": "ACTION_AWARE_QUEUE_ESM",
                    "extras": {
                        "esm": [
                            {
                                "esm": {
                                    "esm_instructions": "How many stars do you feel like answering?",
                                    "esm_replace_queue": true,
                                    "esm_submit": "Submit",
                                    "esm_title": "Test of ESM star scale",
                                    "esm_type": 4
                                }
                            }
                        ]
                    },
                    "type": "broadcast"
                },
                "schedule_id": "ask_stars",
                "trigger": {
                    "hour": [
                        10,
                        12,
                        14,
                        16,
                        18,
                        20,
                        22
                    ]
                }
            }
        },
        {
            "package": "com.aware.phone",
            "schedule": {
                "action": {
                    "class": "ACTION_AWARE_QUEUE_ESM",
                    "intent_action": "ACTION_AWARE_QUEUE_ESM",
                    "extras": {
                        "esm": [
                            {
                                "esm": {
                                    "esm_instructions": "How many stars do you want to answer?",
                                    "esm_likert_max": 6,
                                    "esm_replace_queue": true,
                                    "esm_submit": "Submit",
                                    "esm_title": "Test of ESM star scale",
                                    "esm_type": 4
                                }
                            },
                            {
                                "esm": {
                                    "esm_instructions": "answer yes or no randomly.",
                                    "esm_radios": [
                                        "yes",
                                        "no"
                                    ],
                                    "esm_submit": "OK",
                                    "esm_title": "Yes or no?",
                                    "esm_type": 2
                                }
                            }
                        ]
                    },
                    "type": "broadcast"
                },
                "schedule_id": "ask_random",
                "trigger": {
                    "random_intervals": {
                        "N": 24,
                        "end": [
                            22,
                            0
                        ],
                        "min": 15,
                        "start": [
                            10,
                            0
                        ]
                    }
                }
            }
        }
    ]
}
```

## General format for schedules
Please find the general format for schedules below:

```
{
    "schedule_$NAME": [
     $schedule_object,
     $schedule_object,
     ...
    ]
}
```
```
$schedule_object =
        {
            "package": "com.aware.phone",
            "schedule": {
                "action": {
                    "class": "ACTION_AWARE_QUEUE_ESM",
                    "intent_action": "ACTION_AWARE_QUEUE_ESM",
                    "extras": $extras_rows,
                    "type": "broadcast"
                },
                "schedule_id": "ask_random",
                "trigger": {
                    $triggers
                }
            }
        }
```
Format for $extras_rows.  Note: Koota converts this into [{"extra_key": key, "extra_value": value}, ...] automatically, Aware does *not* use it in the form below.
```
$extras_rows = {
"key": "value"
}
```
Format to make an ESM:
```
$extras_rows = {
                        "esm": [
                            {
                                "esm": {
                                    "esm_instructions": "How many stars do you feel like answering?",
                                    "esm_likert_max": 6,
                                    "esm_replace_queue": true,            # if True, remove previous unanswered ESMs.
                                                                          # these three only for first notification.
                                    "esm_notification_timeout": 1800      # seconds, remove notification
                                    "esm_expiration_threshold": 1800      # seconds, expire ESM.
                                    "esm_submit": "Submit",
                                    "esm_title": "Test of ESM star scale",
                                    "esm_type": 4
                                }
                            },
                            ...,
                            ...
                        ]
                    }
```
Format for trigger:
```
                "trigger": {
                    "random_intervals": {
                        "forward_time": seconds,     # compute timestamps this far forward in future.
                        "N": 24,
                        "end": [
                            22,
                            0
                        ],
                        "min": 15,
                        "start": [
                            10,
                            0
                        ]
                    }
                }
```
## ESM types
### Free text (1)
```
{"esm":
{"esm_type":1,
"esm_title":"Freetext",
"esm_trigger":"an esm queue from AWARE",
"esm_submit":"OK",
"esm_instructions":"Open-ended text input"}}
```
### Radio buttons (2)
"Other" is a special value which gives an extra text field.  The text "Other" can be redefined in strings.xml.
```
{"esm":{"esm_type":2,"esm_radios":["Radio 1","Radio 2"],"esm_title":"Radios",
"esm_instructions":"Radios ESM","esm_submit":"OK"}}
```
### Checkbox (3)
The special text "Other" is handled as above.
```
{"esm":{"esm_type":3,"esm_checkboxes":["Option 1","Option 2","Other"],
"esm_title":"Checkbox","esm_submit":"OK",
"esm_instructions":"Multiple choice is allowed"}}
```
### Lickert (4)
```
{"esm":{"esm_type":4,"esm_likert_max":5,"esm_likert_max_label":"Great",
"esm_likert_min_label":"Poor","esm_likert_step":1,"esm_title":"Likert",
"esm_instructions":"Likert ESM","esm_submit":"OK"}}
```
### Quick answer (5)
There are buttons and you just click one of them - sort of like radio buttons but with less clicks
```
{"esm":{"esm_type":5,"esm_quick_answers":["Yes","No"],
"esm_instructions":"Quick Answers ESM"}}
```
### Sliding scale (6)
```
{"esm":{"esm_type":6,"esm_scale_max":100,"esm_scale_min":0,"esm_scale_start":50,
"esm_scale_max_label":"Perfect","esm_scale_min_label":"Poor",
"esm_scale_step":10,"esm_title":"Scale","esm_instructions":"Scale ESM",
"esm_submit":"OK"}}
```
### Free text, numeric (9)
```
{"esm":{"esm_type":9,"esm_title":"Numeric",
"esm_instructions":"The user can enter a number","esm_submit":"OK"}}
```
### Web (10)
```
{"esm":{"esm_type":10,"esm_title":"ESM Web",
"esm_instructions":"Please fill out this online survey. Press OK when done.",
"esm_submit":"OK","esm_url":"https://www.google.com"}}
```
### Sequential questions
```json
{"esm":{"esm_type":5,"esm_quick_answers":["Yes","No"],
        "esm_title":"Is this a good time to answer?",
        "esm_flows":[
            {"user_answer":"Yes","next_esm":{"esm":{"esm_type":8,"esm_title":"Your mood",
                                                    "esm_instructions":"Choose the closest to how you feel right now.",
                                                    "esm_submit":"Thanks!"}}},
            {"user_answer":"No","next_esm":{"esm":{"esm_type":2,"esm_radios":["Eating","Working","Not alone"],
                                                   "esm_title":"Why is that?","esm_submit":"Thanks!"}}}]}}
```


