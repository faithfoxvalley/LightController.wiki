# General Settings

```yml
# Name of the MIDI device, or blank to pick the first one
midi_device: 
# Scene to load on startup
default_scene: Scene
# The default transition time in seconds for switching scenes
default_transition_time: 1
```

# Scene Settings

Scenes are used to store lighting configurations. 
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

## Scene Inputs

See the sidebar