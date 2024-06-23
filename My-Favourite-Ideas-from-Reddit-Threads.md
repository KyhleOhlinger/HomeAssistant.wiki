* All of the notes here have been combined from comments in various reddit threads that I found useful, **these words are not my own!**

# Basic Idea
The best home automation platform is the one you meticulously build yourself using Home Assistant and products that don't require cloud access to function. It supports the broadest number of devices and has the most capable features. It requires a lot of effort, at least some technical savvy, and is always a work in progress. That's not something many people can handle.

A well designed home automation setup will have the following characteristics:

1. Hardwired sensors/devices where possible. Wired devices are more reliable, more secure, and cheaper. Very hard to do at scale outside new construction.
2. Avoids cloud based products like the plague in favor of local control.
3. Limits the number of Wifi devices to only those that are necessary and instead uses Zigbee and/or Z-wave instead. Wifi often has cloud dependencies, isn't secure, is too power-hungry for battery-powered devices, and slows down your wireless network.
4. Still works manually like a dumb home. If you are putting covers over light switches because you don't want people to touch them you've failed.
5. Does not use voice or a phone app for control except in cases that's actually useful (hardly ever). Voice is just a clunky form of manual control and a privacy concern if you are using Google/Amazon/Apple. Same goes with an app. Your interaction with a true smart home should require as little human interaction as possible and thing should just happen on their own when needed.

# What to Buy in Terms of Tech
1. Z-wave is more reliable, has better range, no interference issues with Wifi, and no compatibility issues between vendors compared to Zigbee. The problem is there are a lot less options for sensors and all they cost 3x as much. Switches it's not 3x but they cost more too. At this point I'd suggest sticking with Zigbee 3.0 certified devices as those will be nearly as issue-free vs the order Zigbee 2.0 stuff. It's not a major issue to run both Z-wave and Zigbee though. Both are mesh networks so you need powered (not battery) devices to act as repeaters
2. **Light switches:** Inovelli Blue series or Zooz (Zigbee 3.0) or Inovelli Red series, Zooz, or GE/Jasco (Z-wave)
1. **Door locks:** Schlage connect (Zigbee 3.0 or Z-wave)
1. **Cameras:** Reolink - POE
1. **Video Doorbells:** Reolink - POE if possible but Wifi if not
1. **Smart bulbs:** Phillips Hue (Zigbee 3.0)
1. **Sensors:** (PIR Motion, window/door, leak, temp/humidity) - The NEW Aqara Zigbee 3.0 T1 stuff. This is harder to find as it's new and costs a little more but is worth it. Bed Buy is supposedly selling these now. Aliexpress you can get it a LOT cheaper you just have to be careful you are getting the right versions.
1. **Smart outlets:** there are several.. Sonoff Zigbee 3.0 stuff is good.
1. **Zigbee Dongle:** (you use this instead or hubs for Home Assistant) - Sonoff Zigbee Dongle P (**not e**) - These can be flashed as repeaters (routers) and work really well for that too)

As far as I am concerned Home Assistant is the best "hub" out there. You can run it on just about any hardware (raspberry pi, to bare metal x86, to VM on a hypervisor like Proxmox). It supports Bluetooth, WiFi, Z-wave, Zigbee, Thread, and Matter. Its founding principals are local control, you own your data, and privacy. You can automate to your heart's content. I also believe it has very robust energy monitoring (not using myself, as I haven't installed all the proper sensors).

# Where to put Automation from the Start
1. Ethernet ports in every room. Especially behind where any TV may go. (CAT 6 ethernet everywhere)
2. Plan out any camera locations, POE ready to those along with APs.
3. Smart switches in every room. (e.g. Lutron Caseta)
4. Wall sockets. Everywhere.
5. Home Assistant as the hub 
6. Smart Lights if you don't want switches (Hue bulbs are great!)

# If you are a Home Owner
1. Phyn+ for monitoring water use and detecting leaks
2. Racio for controlling irrigation.
3. Thermostat + temp sensors
4. Smart plugs everywhere

# Favourite Ideas from Reddit

## Vacuum
It cleans whenever I leave the house and have been away for at least 30 minutes, provided it hasn't already been cleaned that day. Additionally, I've set it up to not return to the base after cleaning on two days of the week. Instead, it parks itself in front of the kitchen trash can. That way, when I come home, I always remember to empty the vacuum.

## Shutters
I automated my electronic roller shutters (commonly used here in Germany) which are mounted outside the windows. This means that when my PC is on and the sun reaches a certain angle and height, the blinds automatically lower. However, they only come down just enough to block the sun, allowing me to still enjoy the beautiful view of the outdoors.

## Garage Doors
Turned my dumb Garage Door motor with an ESP8266 running esphome and making it smart. If I open my garage door which just opens the relay at the motor, itll also trigger my lights in the garage to turn on for 5 min. I also hooked up a PIR under the motor so it'll trigger the lights if we walk into the garage. On top of the relay for the door and the PIR sensor, I also put one of those HC-SR04 ultrasonic sensors at the base of the door so it tells us the exact open position of the door. The NodeMCU is running ESPEasy.

So both my phone and I added a bluetooth beacon to my car. My phone has to come home and my car has to connect to the esphome garage door opener. This stops false alerts like if I left and came back (didnt take my car), cause i go through the front door then.

## Bedroom Light Night Routine
My simplest is my favorite - LED strip under the perimeter of the bed which turns on to give enough light to walk to the bathroom at night. There's a motion sensor on each side, and conditions for ambient lux. Just a single esp8266 and it's been perfectly reliable every night.

## Bathroom Light Night Routine
My bathroom lights automatically turn on when you walk in, and off 10min after you leave. From midnight to sunrise they automatically turn on to 5% when you walk in so it doesn't destroy your eyes when you need to go at night.

## Cameras
My cameras all have AI, the built in for the ReoLink doorbells and Frigate for my other Reolink cameras. When a person enters my property at night the lights come on. If they ring a doorbell a photo of them pops up on any TV in the house that happens to be on. Frigate can also detect cars. I have an automation where I can ask Home Assistant to notify me when a visitor arrives and it will announce verbally when someone pulls into my driveway. Frigate is also working on detecting different delivery vehicles (Amazon, UPS, USPS, Fedex, etc), it can detect certain types of animals and other things. Maybe you want to turn the sprinklers on if the neighbor's dog enters your lawn, etc. After Frigate detects a person or vehicle there are also other AI tools you can send an image to do facial req or license plate ID. The point is there is a lot of possibilities and things you won't think of and the capabilities only improve every year.

## Laundry
Our washer & dryer are in the basement and we used to regularly forget we had laundry in them. Now they text me & my wife when they finish, but only if we’re home. If we’re not home then it checks again every 15 minutes to see if either of us are home. Once it knows one or both are home then it texts only whoever is home.

## Night Routine
I really like having a button next to my bed that shuts down my entire house when it's time for bed. All indoor lights turn off, white noise machine I use for sleep turns on, Ring alarm activates, all my audio equipment (computer speakers, tube headphone amplifier) turn off.

## Bathroom
Auto-shutoff for bathroom fan after a shower. I messed around with humidity sensors for this one but they were too finicky. Now I just have it shut off after it's been on 40 minutes.

## Front Door
Front door auto-unlock - this one's a bit controversial, but it works for me and I'm confident that my implementation is secure. But damn, it's really nice to have the door just unlock for me when I walk up, especially when my hands are full.

## General Lighting Strips
Storage lighting - I have lights under every sink, in the pantry, and in the storage closet, all of which are controlled by their respective door sensors.

## Theater Mode Home
Auto-volume adjustments - like in theater mode, my receiver volume gets automatically adjusted based on the media playing, so I'm not scrambling for the remote if things start off too loud.

Theater mode - my Chromecast in the living room or my Plex server playing certain media will trigger theater mode, which raises the receiver volume, turns off any lights in that area, and closes the shades. If it's a movie, the lights slowly turn back on near the end of the movie. Motion sensors in that room and the hallway are disabled unless the media is paused. At night, lights that come on with motion are dim while this mode is active.

## Motion Sensors
Motion sensor occupancy/vacancy in the bedrooms. Not finding every damn light in the house on when no one is using them is so nice

## Kitchen
Oven reminder - I have an old oven that has a light that turns off when it's reached its target temperature. But the light is hard to see and useless if you're in another room. I have a smart energy meter which allows me to read realtime usage. Using the derivative of the actual power draw, I can trigger a notification when the oven has reached its temperature and thus the power usage drops by a large amount.
