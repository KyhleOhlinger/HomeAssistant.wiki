# Weather Display

This is two different ideas:
1. Within the Smart Hub / Home Assistant dashboard, create a weather station which provides cool images and funny recommendations on what to wear that day ([Link](https://www.reddit.com/r/homeassistant/comments/1cvhu5j/dalle_weather_dashboard/))
2. Provide a funny suggestion on what to wear based on the days weather forecast. This will need to be hooked into:
    - Door sensor to detect when a dresser / cabinet has been opened in the morning
    - From there, turn on a smart speaker and provide a funny suggestion for what to wear along with the weather update.

# Presence Detection
The idea here would be to use a combination of:
- GPS from home assistant mobile
- Presence / motion detectors (depending on how motion detectors work, we may need to get presence detectors)

The goal of this would be:
- If everyone has left the house, turn off the lights in the house
- When we are close to home, turn the lights back on

# Nighttime Bedroom Lights
By combining the LED light strips and the motion sensors in the bedroom, we were able to:
- Determine if someone is moving towards the bathroom door (Hue motion sensor)
- Turn on the LED light strip in the bedroom / bathroom
    - Use the red/blue light at 2% to ensure that the light isn’t too bright and doesn’t cause us to wake up too much. 
    - Automatically turns off after 2 min.

# Temperature Monitoring
Through the use of the temperature monitors within the house, we will eventually be able to combine them with:
- Smart thermostat 
- Door/window sensors
- Presence / GPS sensors
Idea being to:
- Determine if doors & windows are closed
- Determine if we are at home
- Turn aircon on/off based on criteria within the house

# Movie Night
The idea would be to combine:
- Philips Hue Bulbs
- Chromecast / Smart TV
- Smart blinds

With the goal of clicking a button on the hub and:
- TV turns on
- Lights dim / go into movie mode
- Blinds automatically close (will require the purchase of smart blinds)

# Mood Lighting
The idea is that (depending on mood), combine smart speakers and hue lights to set the mood within the house (light settings & ambient sounds). Examples of moods, e.g.:
- Rainforest
- Cafe
- Tavern

This will require the purchase of:
- Zigbee enabled smart speakers

