# Config examples
Sensors and ESMs can be set up individually according to the study needs. 
The list of sensors and their accepted values can be found in the following lists:

- List of Aware settings [1, always up to date from aware-client](https://github.com/denzilferreira/aware-client/blob/master/aware-core/src/main/java/com/aware/Aware_Preferences.java)
- List of Aware settings [2, shorter from aware-server](https://github.com/denzilferreira/aware-server/blob/master/aware_dashboard.sql#L297)

In addition, documentation and explanation of the different options for ESM questions can be found in the aware framework documentation webpage:
- Aware docs on ESM: http://www.awareframework.com/esm/

## CxAalto-custom settings
* `location_save_all`: if true, save all locations (otherwise, only send data that is different enough).  Note!  You also want `min_location_gps_accuracy=0` and `min_location_network_accuracy=0` or else you will also miss points.  These are not accuracy, but movement threshold!


## Example of different sensors:
Note: When you add values to the "extra" freeform text box, *everything* must be in an "aware_config" outer key.  This is missing from some of the examples below.

The sensors can be configured according to the aforementioned lists. To set up a sensor, use the 
``` "setting_name": value ``` syntax. You can configure different sensors by adding a comma.  An example is provided:

```
{"aware_config":
  {
    "sensors": {
        "status_battery": true,
        "status_screen": true,
        "status_location_gps": true,
        "status_location_network": true
    }
  }
}
```


## Geofence example
```
{
   "aware_config": {
      "sensors": {
         location_geofence: "60.166616,24.943245,300 rect,60.168959,24.947429,60.166457,24.952528"
      }
   }
}

or, for example:
location_geofence: "60.185222,24.821330,700 rect,60.171101,24.914507,60.160396,24.821774"

```

## Basic study config:
This is an example of how a basic study configuration would look like. Please note the study configurations below ``` "aware_study":``` 

```
{
    "aware_config": {
        "sensors": {
            "expiration_time": 600,
            "frequency_accelerometer": 200000,
            "frequency_applications": 30,
            "frequency_bluetooth": 300,
            "frequency_clean_old_data": 4,
            "frequency_light": 60000000,
            "frequency_location_gps": 1200,
            "frequency_location_network": 1200,
            "frequency_proximity": 60000000,
            "frequency_webservice": 60,
            "frequency_wifi": 600,
            "min_gps_accuracy": 0,
            "min_network_accuracy": 0,
            "status_accelerometer": true,
            "status_applications": true,
            "status_battery": true,
            "status_bluetooth": false,
            "status_calls": true,
            "status_communication": true,
            "status_crashes": true,
            "status_keyboard": false,
            "status_light": true,
            "status_location_gps": true,
            "status_location_network": true,
            "status_messages": true,
            "status_notifications": true,
            "status_proximity": true,
            "status_screen": true,
            "status_wifi": true,
            "unlocked": false,
            "webservice_wifi_only": true
        }
    },
    "aware_study": {
        "researcher_contact": "contact",
        "researcher_first": "firstname",
        "researcher_last": "lastname",
        "study_description": "description here",
        "study_name": "description"
    }
}
```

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
