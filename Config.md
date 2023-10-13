## General Settings

```yml
# Name of the MIDI device, or blank to pick the first one
midi_device: 
# Scene to load on startup
default_scene: Scene
# The default transition time in seconds for switching scenes
default_transition_time: 1
```

## DMX Settings

This is where you can configure the devices that are on your DMX network. Only one universe is supported at this time.
```yml
## DMX settings
dmx:
  # The index of the DMX device to use, starting at 0
  dmx_device: 0
  # List of all light fixture profiles
  fixtures:
  # List of all light fixture addresses
  addresses:
```
See the [fixtures page](https://github.com/austinvaness/LightController/wiki/Fixtures) for how to configure profiles and addresses


## Scenes

Scenes are used to store lighting configurations, and only one can be active at the same time. Each scene has a collection of inputs that determine what color and intensity the lights will be. Each input can only be assigned to one fixture.
```yml
# List of lighting scenes
scenes:
- name: Scene
  # The amount of time in seconds to use as a transition into this scene
  # If left blank, the lighting controller will use the default value instead
  transition_time: 
  # The order that lights should turn on during the transition, or blank for no animation
  # Use multiple sets of fixture_ids seperated by semicolons
  animation:
  # The midi note and channel that will activate the scene
  midi_note:
    channel: 1
    note: 0
  # List of Bacnet event names to trigger with the scene
  bacnet_events:
  # The scene input list
  inputs:
```
Possible inputs:
- [Color Input](https://github.com/austinvaness/LightController/wiki/Color-Input)
- [Gradient Input](https://github.com/austinvaness/LightController/wiki/Gradient-Input)
- [ProPresenter Input](https://github.com/austinvaness/LightController/wiki/ProPresenter-Input)
- [Animated Input](https://github.com/austinvaness/LightController/wiki/Animated-Input)
- [Debug Input](https://github.com/austinvaness/LightController/wiki/Debug-Input)

See the [BACnet page](https://github.com/austinvaness/LightController/wiki/BACnet) for more information on using BACnet