`!color_input` allows you to specify a color in RGB or HSV format.
Use an [online color picker](https://www.google.com/search?q=color+picker) to get the values.
```yml
  - !color_input
    # RGB color with each value between 0 and 255
    rgb:
      red: 255
      green: 255
      blue: 255
    fixture_ids: 1,2,4
    intensity: 40%
  # OR
  - !color_input
    # HSV color with hue and saturation as a percentage
    hsv: 
      hue: 60
      saturation: 20%
    fixture_ids: 1,2,4
    intensity: 40%
```