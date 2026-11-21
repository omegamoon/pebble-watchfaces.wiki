# Omegamoon-VI Watchface

Omegamoon-VI is a highly configurable analog watchface inspired by bold retro instrument watches. It combines a dark dial, contrasting color field, applied indices, sculpted hands, and an easy-to-read day and date display.

## Supported watches

Omegamoon-VI is designed specifically for:

- Pebble Time 2
- Pebble Round 2

## Clock and display

The watchface provides:

- Analog hour and minute hands
- Optional second hand
- Day and date display
- Separate layouts optimized for rectangular and round displays
- Configurable display colors

The colors of the following elements can be personalized:

- Dial
- Contrasting field
- Indices
- Hour and minute hands
- Second hand
- Day and date display

## Weather

Omegamoon-VI can show live weather in several layouts:

- Large current-condition icon with temperature
- Compact four-day forecast
- Current weather and forecast together
- Current conditions inside the compact forecast row
- Large current weather at the top when the forecast is disabled

When the large current-weather display is disabled, current conditions appear in the first compact forecast cell, followed by the next three days.

When the forecast is disabled, the large current-weather display moves to the top of the screen.

### Weather features

- Current conditions
- Current temperature
- Four-day forecast
- Celsius or Fahrenheit
- GPS-based location
- City search
- Manual coordinates
- Refresh intervals from 30 minutes to 3 hours
- Separate day and night icons

Weather conditions include:

- Clear
- Fair
- Partly cloudy
- Cloudy
- Fog
- Light rain
- Rain
- Heavy rain
- Thunderstorm
- Sleet
- Light snow
- Heavy snow

Weather functionality requires an internet connection through the paired phone. GPS mode also requires location permission on the phone.

## Weather providers

Weather forecasts and current conditions are provided by [MET Norway](https://www.met.no/) under the Creative Commons Attribution 4.0 license.

City search is provided through [Open-Meteo](https://open-meteo.com/) using geocoding data that includes GeoNames.

## Quiet Time

Omegamoon-VI includes configurable Quiet Time intended to reduce battery usage while you sleep—because who needs weather information while asleep? :-)

During the selected Quiet Time hours, the watchface:

- Hides weather information
- Pauses weather updates
- Disables the second hand

The clock continues running normally.

Quiet Time can be enabled or disabled, and its start and end hours can be configured. If the start and end hours are equal, Quiet Time remains active throughout the entire day.

## Configuration

Open the watchface settings through the Pebble mobile application to configure:

- Second-hand visibility
- Watchface colors
- Current-weather visibility
- Forecast visibility
- Temperature units
- Weather refresh interval
- GPS or city-based location
- Manual coordinates
- Quiet Time
- Quiet Time start and end hours

Settings are stored on the paired phone and sent to the watch.

## Privacy

Omegamoon-VI uses location and internet services only to provide weather functionality. The developer does not operate an intermediary weather server and does not receive users' coordinates, city searches, settings, or weather data.

For complete details, see the:

[Omegamoon-VI Privacy Policy](https://github.com/omegamoon/pebble-watchfaces/wiki/Privacy-Policy)

## Support and issue reporting

Questions, bug reports, and feature suggestions can be submitted through GitHub Issues:

[Report an issue](https://github.com/omegamoon/pebble-watchfaces/issues)

When reporting a problem, please include:

- Omegamoon-VI version
- Watch model
- Phone platform, if relevant
- Weather and layout settings involved
- Steps to reproduce the problem
- Screenshot or photograph, if useful

Please do not post precise home coordinates or other sensitive personal information.

## Version history

### Version 1.0.0

Initial release featuring:

- Configurable analog watchface
- Day and date display
- Current weather and temperature
- Four-day forecast
- GPS, city search, and manual coordinates
- Celsius and Fahrenheit support
- Day and night weather icons
- Customizable colors
- Optional second hand
- Battery-conscious Quiet Time
- Pebble Time 2 and Pebble Round 2 support