`!propresenter_input` uses the media that is showing on screen to generate the colors. The lighting controller will only look up the media once when the scene is activated, so if you change the background without reactivating the scene it will not update the light color.
```yml
  - !propresenter_input
    # True if you want the lights to change color while the media is playing, otherwise false
    has_motion: false
    # Minimum desired intensity
    min_intensity: 60%
    # Saturation where 100% is full color and 0% is white
    saturation: 100%
    fixture_ids: 7-13,6,14-20
    intensity: 90%
```

**Do not use animated_input and propresenter_input at the same time in the same scene**

# Global Settings
The following settings must be configured in order to use ProPresenter inputs:
```yml
# ProPresenter settings
pro:
  # IP and port from ProPresenter network settings in this form: http://ip-address:port/v1/
  api_url: 
  # Path to the media assets folder, usually located in the Documents folder
  media_assets_path: 
```