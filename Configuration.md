# config.json

You can configure tuya-mqtt by modifying the `config.json` file - in fact, you're not going to get very far until you do so ;)

This file consists of 2 sections. The first section controls how we connect to your MQTT broker, then the second section controls the interaction with your tuya devices.

## MQTT

**tuya-mqtt** requires an authenticated connection to your MQTT broker. ... sorry guys, but if you're not using a vanilla user/pwd authentication model, then things aren't going to work. ... but feel free to submit a pull request if you fancy adding other auth models :)

The mqtt section looks a little like this:

```
    "mqtt": {
        "broker_address": "192.168.0.2",
        "port": 1883,
        "clientId": "tuya-mqtt",
        "username": "mqtt-user",
        "password": "s3cretP@ssw0rd",
        "root_topic": "tuya"
    },
```

### broker_address
This is the IP address of your MQTT broker - e.g. `"192.168.0.2"`.

### port
This is the port on which your MQTT broker listens - most likely, the default value `1833`.

### clientId
This is the unique id that tuya-mqtt presents itself to the MQTT broker with - you can probably just leave this as the default value `"tuya-mqtt"`.

### username
This is the username that tuya-mqtt will use for authenticating with your MQTT broker. If you don't know what to enter here, then I'm afraid I can't help you very much ... apart from pointing you [here](http://www.steves-internet-guide.com/mqtt-username-password-example/) if you're using Mosquitto.

### password
... erm ... see comments for *username* ...

### root_topic
tuya-mqtt publishes (and subscribes to) topics of the following form:

`<root_topic>/<device_id>/<subject>`

You can set the `root_topic` here ... although I suggest you just leave this as `tuya`.

... more on the `device_id` in the next section ...

## devices

The devices section contains the configuration details to allow tuya-mqtt to interact with your tuya outlet devices.

It will look something like this:

```
   "devices": [
        {
            "id": 1,
            "deviceIp": "192.168.0.120",
            "deviceId": "0123456789abcdef0000",
            "deviceKey": "fedcba9876543210",
            "currentDps": 4,
            "powerDps": 5,
            "voltageDps": 6
        },
        {
            "id": 2,
            "deviceIp": "192.168.0.121",
            "deviceId": "0123456789abcdef0001",
            "deviceKey": "fedcba9876543210",
            "currentDps": 4,
            "powerDps": 5,
            "voltageDps": 6
        },
```
### id
...

### deviceIp
...

### deviceKey
...

### currentDps
...

### powerDps
...

### voltageDps
...

