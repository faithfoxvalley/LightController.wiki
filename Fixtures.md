## Fixture Profiles

The fixture profile list is where you define how the lights are hooked up to the DMX system. Each profile has the following structure:
```yml
    # The name of the fixture
  - name: 
    # The total number of DMX channels this fixture uses
    dmx_length: 3
    # A list of color values that correspond to each fixture
    address_map:
```
The `address_map` setting supports the following color values:
- Red, green, blue, white, or amber
- An RGB hex code color
- A color temperature
- Intensity
- A simple number between 0 and 255
- A blank line to indicate 0

Some examples of complete light fixture profiles:
```yml
  - name: RGBW
    dmx_length: 4
    address_map:
    - red
    - green
    - blue
    - 2700k
```

```yml
  - name: Lightbar
    dmx_length: 13
    address_map:
    - red
    - green
    - blue
    - white
    - amber
    - 
    - intensity
    - 255
```

## Fixture Addresses

The fixture addresses is where you define how the lights are actually hooked up to the DMX system. Each fixture that you define in this list will be assigned an id in the order that they are listed.

Each address has the following structure:
```yml
    # The name of the fixture
  - name: Fixture
    # The DMX start address of the first light fixture
    start_address: 1
    # The number of light fixtures at this address
    count: 1
```