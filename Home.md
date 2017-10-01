# Welcome to the Sonoff-Touch-WallSw wiki!

WORK IN PROGRESS

## Configuration
When the Sonoff-Touch-WallSw is initially started and connected to at the accesspoint "Sonoff-Touch-WallSw" there are a few parameters that can be configured:

* SSID
* Password
* Unit Id
* Group Id

## MQTT
The firmware handles two "objects" in the sonoff device; relay and switch.
The relay is obviously the internal relay turning on lights or whatever.
The switch is the touch interface.

### Subscribed topics
#### event/{unitid}/relay
Enables MQTT messages to turn on, turn off, toggle or query status of the relay.
Acceptable payloads are: 0, off, 1, on, X, toggle, S, and status.

### Published topics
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