# config.json

You can configure tuya-mqtt by modifying the `config.json` file - in fact, you're not going to get very far until you do so ;)

This file consists of 2 sections. The first section controls how we connect to your MQTT broker, then the second section controls the interaction with your tuya devices.

## MQTT

**tuya-mqtt** requires an authenticated connection to your MQTT broker. ... sorry guys, but if you're not using a vanilla user/pwd authentication model, then things aren't going to work. ... but feel free to submit a pull request if you fancy adding other auth models :)

The mqtt section looks a little like this:

```
    "mqtt": {
        "broker_address": "<ENTER YOUR MQTT BROKER ADDRESS HERE>",
        "port": 1883,
        "clientId": "tuya-mqtt",
        "username": "<YOUR MQTT BROKER USER NAME>",
        "password": "<YOUR MQTT BROKER PASSWORD>",
        "root_topic": "tuya",
        "qos": 2
    },
```

### broker_address
...
### port
...
### clientId
...
### username
...
### password
...
### root_topic
...
### qos
...


## devices