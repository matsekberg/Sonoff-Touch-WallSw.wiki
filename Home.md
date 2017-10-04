# Welcome to the Sonoff Touch WallSw wiki!

Firmware to use a Sonoff Touch device as a wall switch with integrated relay, MQTT and WiFi capabilities.

!!! WORK IN PROGRESS !!!

## General

Features:
* Supports OTA update (from Arduino IDE)
* Includes WiFiManager for easy configuration and WiFi configuration.
* Communicates via MQTT.
* Senses long and short touches, used for single and group actions.

Runs on this harware:
http://sonoff.itead.cc/en/products/residential/sonoff-touch

Based on this work:
https://github.com/davidmpye/Sonoff-Touch-MQTT

## Flashing

Flashed in Arduino IDE with these parameters:
* Board:       Generic ESP8285 Module
* Flash size:  4M (1M SPIFFS)

If flashing OTA, select the port corresponding to the device you want to flash. When uploading enter the password "UPDATE_PW" when requested to.  
If there are errors during the upload, try to enter a wrong password, then the correct one.

## Configuration
Configuration of the firmware is done by a WiFiManager. The device acts as an accesspoint named "Sonoff-Touch-WallSw". Connect to it with a smartphone using password "wificonfig" will start a captive web portal where the configuration can be set.

There are two ways to set the device in configuration mode:
* When the device is initially flashed
* If the touch sensor of the device has been touched for more than 15 seconds and the released

These are the parameters that can be configured:

* SSID - the SSID to connect to
* Password - Password to use for connection
* MQTT server URL
* MQTT server port
* MQTT server user
* MQTT server password
* Unit Id - Unique identifier of the device
* Group Id - An optional group id to combine devices with the same group id

## Operation

When the touch sensor is touched the internal relay is toggled and some MQTT messages are sent, one for the touch event and one for the status change of the relay.  
With MQTT messages it is also possible to set or change the status of the relay.  
And by using logic in for example node-red, magical things can be accomplished such as maneuvering groups of lights and many switches work together for example in a corridor with a switch in each end.

## MQTT
The firmware handles two "objects" in the sonoff device; relay and switch.  
The relay is obviously the internal relay turning on lights or whatever.
The switch is the touch interface.

### Subscribed topics

#### ping/nodes
When  a message is received on this topic a pong-message will be on the pong topic, see published topics below.

#### action/{unitid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of the relay.
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.

#### action/{groupid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of the relay, uses groupid.  
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.

### Published topics

#### pong/{unitid}/status
When the device connects to the MQTT broker a message "connected" will be published on this topic.

#### pong/{unitid}/meta
A message containing metadata of the device is published on this topic when a ping-topic message has been received.  
Currently:     {"cfg_version":"004WASW","mqtt_server":"10.0.1.50","mqtt_port":"1883","unit_id":"thsw1","group_id":"thswgrp1","local_ip":"10.0.1.29","rssi":-59,"chip_id":"3ba253","uptime":15}

#### event/{unitid}/switch
A message is sent when the sonoff device is touched between 0.1 and 1 second.  
0 if the relay was ON.  
1 if the relay was OFF.  

#### event/{groupid}/switch
A message is sent when the sonoff device is touched longer than 1 second.  
0 if the relay was ON.  
1 if the relay was OFF.  
A status message (below) is also sent if the relay changed state.  

#### status/{unitid}/relay
A message that is sent whenever the relay changes state.  
0 when the relay turns off.  
1 when the relay turns on.  