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

### broker_address *(required)*
This is the IP address of your MQTT broker - e.g. `"192.168.0.2"`.

### port *(required)*
This is the port on which your MQTT broker listens - most likely, the default value `1833`.

### clientId *(required)*
This is the unique id that tuya-mqtt presents itself to the MQTT broker with - you can probably just leave this as the default value `"tuya-mqtt"`.

### username *(required)*
This is the username that tuya-mqtt will use for authenticating with your MQTT broker. If you don't know what to enter here, then I'm afraid I can't help you very much ... apart from pointing you [here](http://www.steves-internet-guide.com/mqtt-username-password-example/) if you're using Mosquitto.

### password *(required)*
... erm ... see comments for *username* ...

### root_topic *(required)*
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
            "deviceKey": "fedcba9876543210"
        }
   ]
```
### id *(required)*
This is a unique number that tuya-mqtt uses for exposing your device on an MQTT topic - e.g. `tuya/1/control` where the `1` is the `id`.

You just need to choose a unique number to assign here for each device.

### deviceIp *(required)*
This is the **static** IP address of your tuya device, to allow tuya-mqtt to talk to the device (e.g. power outlet) on your network

### deviceId / deviceKey *(required)*
This is where things can get tricky ... in order to configure your device correctly here, you will need to know the `deviceId` and `deviceKey` properties for your tuya devices. This can be a bit tricky to figure out, and there are quite a few write-ups scattered around the web that will walk you through how to get at this information.

... if you don't have this information already, then I suggest you start [here](https://github.com/codetheweb/tuyapi).

### currentDps *(optional)*
If your socket generates update information that includes current (Amps) information, then it will be in a "dps" value - I've only been able to test my devices - they have this set to `4`.

### powerDps *(optional)*
If your socket generates update information that includes power (Watts) information, then it will be in a "dps" value - I've only been able to test my devices - they have this set to `5`.

### voltageDps *(optional)*
If your socket generates update information that includes voltage information, then it will be in a "dps" value - I've only been able to test my devices - they have this set to `6`.

---
# OpenHAB configuration

(Please see the example `.things` and `.items` files in the repo for more details...)

## Things

(to do)

## Items

(to do)
