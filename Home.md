## Overview
This guide will allow you to control the Badge of Awesome using APIs. This guide will explain how to use APIs to change the display of the badge. 

The badge requires a wifi connection and the credentials for the wifi badge are stored on the WeMos device. It will need to be updated to adjust the wifi credentials for your wifi network.  Without this connection, the badge will not display anything.

## Hardware
* [WeMos d1 mini](https://amzn.to/48S3g85) (or clone)
* [NeoPixel Matrix](https://amzn.to/4b1EAuZ)
* Cable from WeMos to Badge
* USB cable to WeMos d1 (WeMos needs USB micro connector)

Connect the WeMos module to the LED Pixel board as illustrated below, with the red wire going to the pin labeled “5V”, the white wire going to the pin labeled “G” and the green wire going to the pin labeled “D8”.

<img src="https://raw.githubusercontent.com/alliefm/Badge-of-Awesome/main/Badge%20of%20Awesome%20Fritzing_bb.png" width="800">

## Software
* [Arduino](http://arduinio.cc/) 

## Resources
* Swagger Spec (YAML file)
* Arduino Sketch and supporting config files

(The above are available on GitHub at https://github.com/alliefm/Badge-of-Awesome/)

## Configuration
The WeMos needs a wifi internet connection in order for it to operate and to listen out for commands to change the display.  The wifi information is hard coded on the WeMos device and the following steps must be taken to update the device. 

1. Install Arduino
1. Add Libraries
1. Add WeMos Device
1. Open Badge sketch
1. Edit “config.h” with wifi SSID (network name) and password
1. Upload to WeMos

### Install Arduino
1. Download and install the latest version of Arduino from the [Arduino Software](https://www.arduino.cc/en/software/) page.
1. [Optional] [Learn more](https://docs.arduino.cc/learn/starting-guide/getting-started-arduino/) about Arduino devices and programming

### Add Libraries
1. From the **Sketch** menu, > **Board** > **Board Manager**...  In the text input box type in "**WeMos**". Look for "**ESP8266 by ESP8266**" and select the latest version by clicking on the popup menu next to the **Install **button. Then click on the Install button. After it's installed, you can click the "close" button.

### Add WeMos Device
1. From the **Tools** menu, > **Include Library** > **Manage Libraries**...  In the text input box type in "**NeoPixel**". Look for "**Adafruit NeoPixel by Adafruit**" and select the latest version by clicking on the popup menu next to the **Install** button. Then click on the Install button. After it's installed, you can click the "close" button.

### Open Badge Sketch
1. Download the collection from [GitHub ](https://github.com/alliefm/Badge-of-Awesome/)as a ZIP file and unzip into a folder, noting the destination folder address.
1. Open Arduino and from the File menu select Open and select the folder you unzipped to. Select “APIF_Badge_NeoMatrix.ino” and click Open
1. Edit “config.h”
1. Select the tab titled “config.h” and edit the following two lines to reflect your wireless network credentials

> `#define WIFI_SSID "wifi_name"`

> `#define WIFI_PASS "wifi_password"`

### Upload to WeMos
1. Plug your WeMos module into your computer using the USB micro cable.
1. Use the drop down list at the top of the screen and select “Select other board and port”. Select “LOLIN (WEMOS) D1 mini (clone) from the BOARDS list on the left and the PORT being used by your WeMos module on the right and click OK.
1. Click the Upload button 
1. The program will compile and then upload to your WeMos module. 

Once the software for the module has been updated it will automatically restart and try to connect to the wifi network. Once connected it will show the Verizon logo on the LED panel (assuming the LED panel is connected).

## Usage
APIs are available to change the display mode of the badge, change the displayed text and to change the color displayed.
To use the APIs, follow these steps to create a new OPENAPI spec in Swagger and then use Swagger to make calls to the API.
1. Log into swagger.com (create a new account if needed).
1. Get the 
