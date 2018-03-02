# Welcome to the Navibot-Control wiki!

In this Wiki I will try to explain how I build this project.

## Step 1. Locate and wire up the 3.3v voltage regulator
After opening the Navibot locate the 3.3v voltage regulator. It is clearly marked with text on the main board of the Navibot. This little thing will supply the power to the ESP8266. Solder a red wire to the 3.3v output pin (the middle one) and a black wire to the ground (outer pin at camera side). Make sure these wires are long enough to reach the space where you will put the ESP8266.

![3.3v voltage regulator](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/1.%203.3v%20voltage%20regulator.jpg)

## Step 2. Wire up start/stop and recharge switches
The next step is to wire up two switches. Locate the switches of start/stop and recharge. The other switchs will not be used. Solder a wire to the pins marked by an little arrow. Make sure the wires are long enough. You don't have to solder a ground wire to the switches, because ground is tied together on the Navibot board. The black wire to the switch in the photo is left behind after testing.

![wiring buttons](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/2.%20final%20wiring.jpg)

## Step 3. (optional) Adding a status LED
If you like to have some status feedback, you can add a status LED. I used a 3mm green LED. The status LED blinks during startup to indicate it is searching for WIFI. When it is connected it flashes shortly every 5 seconds or so. When it receives a message or command it lights up for a second.

I placed the LED in one of the empty led 'chimneys' and cut open the top layer. You can make a little hole if you like.
At the bottom of the 'chimney' you have to make some room for the wires. This prevents to lift the top panel and bleeding light of the other leds to the indicators.

![room for status led](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/3.%20room%20for%20the%20status%20led.jpg)
Cut out hole for the status led

![space for wires](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/4.%20space%20for%20the%20wires%20status%20led.jpg)
Cut out for the wires

![status led glued in place](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/5.%20status%20led%20glued%20in%20place.jpg)
Status led glued in place. The photo was taken before the heat shrink tube was placed.

![status led from top](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/6.%20status%20led%20from%20top.jpg)
Status led seen from top.

## Step 4. Creating the PCB
According to the schematics you can create a little PCB with a 2N2222 transistor and a resistor for each connected switch. The orange wires are connected to the switches, the green wires to the ESP8266 and the black wire to ground.

![PCB](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/7.%20little%20custom%20pcb.jpg)
PCB

## Step 5. Hide it in the Navibot
After connecting up all the wires, you can hide all components into the Navibot. The little PCB was wrapped up in heat shrink tubing and the ESP8266 was placed in a little plastic box. They fit perfectly in two cavities in the back of the Navibot.
![ESP8266 and PCB inside the Navibot](https://github.com/richardvdweerd/Navibot-Control/blob/master/images/8.%20ESP%20and%20pcb%20in%20place.jpg)
ESP8266 and PCB inside the Navibot