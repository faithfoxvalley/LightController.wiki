`!strobe_input` is used to flash or generate noise in a light fixture \
Example:
```yaml
  - !strobe_input
    on:
      hsv:
        hue: 0
        saturation: 0
      min_intensity: 55%
      max_intensity: 100%
      min_length: 0.5
      max_length: 1
    off:
      hsv:
        hue: 0
        saturation: 0
      min_intensity: 50%
      max_intensity: 50%
      min_length: 0.5
      max_length: 1
    # Strobe groups; different animation groups will have different random values
    animation: 7-78(1)
```