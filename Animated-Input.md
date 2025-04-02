`!animated_input` is used to create simple animations in the lighting
```yml
  - !animated_input
    # The list of color data points in the animation
    colors:
      # The length of time to mix between this color and the next color
    - length: 0.2
      # The HSV hue of the color
      hue: 0
      # The HSV saturation of the color 
      saturation: 100%
      # The intensity of the light
      intensity: 100%
    - length: 0.4
      hue: 0
      saturation: 100%
      intensity: 100%
    - length: 0.6
      hue: 0
      saturation: 100%
      intensity: 0%
    - length: 0.4
      hue: 0
      saturation: 100%
      intensity: 0%
    # When true, the animation will loop back to the beginning instead of fading to black
    loop: true
    # The order that lights should animate using delay, or blank for no delay
    # Use multiple sets of fixture_ids seperated by semicolons
    delay_animation: 13,14;12,15;11,16;10,17;9,18;8,19;7,20
    # The length of the delay between the first fixture and the last fixture
    delay_length: 0.6
    # Alternative to delay_length; sets the animation scale so that the specified number of whole loops can be seen at once
    delay_scale:
    fixture_ids: 7-20
    intensity: 90%
```

**Do not use animated_input and propresenter_input at the same time in the same scene**