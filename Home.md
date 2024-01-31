## Overview
This guide will allow you to control the Badge of Awesome using APIs. This guide will explain how to use APIs to change the display of the badge. 

The badge requires a wifi connection and the credentials for the wifi badge are stored on the WeMos device. It will need to be updated to adjust the wifi credentials for your wifi network.  Without this connection, the badge will not display anything.  You will also need to update the code for the WeMos device and the YAML file to use the corresponding values for your badge number. If you are using badge 5 you will need to make sure the WeMos code and the YAML/ OpenAPI spec refer to badge 5.  The instructions below walk through these configurations.

## Contents
* [Hardware](#Hardware)
* [Software](#Software)
* [Resources](#Resources)
* [Configuration](#Configuration)
* [Usage](#Usage)
* [Controlling using Postman](#Resources)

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
1. Edit Badge sketch
1. Edit “config.h” with wifi SSID (network name) and password
1. Upload to WeMos

### Install Arduino
1. Download and install the latest version of Arduino from the [Arduino Software](https://www.arduino.cc/en/software/) page.
1. [Optional] [Learn more](https://docs.arduino.cc/learn/starting-guide/getting-started-arduino/) about Arduino devices and programming

### Add Libraries
1. From the **Sketch** menu, > **Board** > **Board Manager**...  In the text input box type in "**WeMos**". Look for "**ESP8266 by ESP8266**" and select the latest version by clicking on the popup menu next to the **Install **button. Then click on the Install button. After it's installed, you can click the "close" button.

### Add WeMos Device
1. From the **Tools** menu, > **Include Library** > **Manage Libraries**...  In the text input box type in "**NeoPixel**". Look for "**Adafruit NeoPixel by Adafruit**" and select the latest version by clicking on the popup menu next to the **Install** button. Then click on the Install button. After it's installed, you can click the "close" button.

### Edit Badge Sketch
1. Download the collection from [GitHub ](https://github.com/alliefm/Badge-of-Awesome/)as a ZIP file and unzip into a folder, noting the destination folder address.
1. Open Arduino and from the File menu select Open and select the folder you unzipped to. Select “APIF_Badge_NeoMatrix.ino” and click Open
1. The code here must match the badge you are using. Edit **APIF_Badge_NeoMatrix.ino** and change every instance of the text "**verizonbadge.badge1mode**" to reflect your badge number. SO if you have badge 5 you will change it to "verizonbadge.badge5mode".
1. Edit “config.h”
1. Select the tab titled “config.h” and edit the following two lines to reflect your wireless network credentials

> `#define WIFI_SSID "wifi_name"`

> `#define WIFI_PASS "wifi_password"`

### Upload to WeMos
1. Plug your WeMos module into your computer using the USB micro cable.
1. Use the drop-down list at the top of the screen and select “Select other board and port”. Select “LOLIN (WEMOS) D1 mini (clone) from the BOARDS list on the left and the PORT being used by your WeMos module on the right and click OK.
1. Click the Upload button 
1. The program will compile and then upload to your WeMos module. 

Once the software for the module has been updated it will automatically restart and try to connect to the wifi network. Once connected it will show the Verizon logo on the LED panel (assuming the LED panel is connected).

## Usage
APIs are available to change the display mode of the badge, change the displayed text and to change the color displayed.
To use the APIs, follow these steps to create a new OPENAPI spec in Swagger and then use Swagger to make calls to the API.
1. Log into swagger.com (create a new account if needed).
1. Click on **File** > **Import URL** and paste https://raw.githubusercontent.com/alliefm/Badge-of-Awesome/main/openapi2.yaml
1. Click OK
1. Edit the OpenAPI spec to change the name of the badge you are using. Look for text similar to "**verizonbadge.badge1mode**" and update every instance of the text to match your badge number. For example, if you have badge 5, you would update the code on line 24 of the OpenAPI Spec to say ""verizonbadge.badge5mode/data""
1. Click the "**Authorize**" button on the right side of the screen, and then click "Close" on the popup screen that follows. This will ensure your API request headers contain the key needed for access permission. Without this, your API call will get a 404 error.
1. You can now send API calls using the "Try it out" functionality for each of the three APIs provided. Look for the green "**POST**" badge in the panel on the right side of the screen next to the API name (something like "verizonbadge.badge1mode/data"). There is a drop-down control to the right of the screen. Toggling this will provide a panel where you will see the "Try it out" button. Click this and try setting the value parameter to a different value however, note the documentation will specify what values are acceptable, for example, the "verizonbadge.badge1color/data" API is expecting an RGB hex value (eg #FF0000 for red and #0000FF for blue).

## Controlling using Postman
**Make sure you edit the API to match the badge you want to control**

If your badge is labelled Badge 4 then change **verizonbadge.badge1mode/data** to **verizonbadge.badge4mode/data**

  Creating an account is beyond the scope of this guide, so I'll assume you already have one set up at [Postman](https://web.postman.co).
#### Github
  Click on the file in this repository called [openapi2.yaml](../blob/main/openapi2.yaml) and look for the button on the right at the top of the code panel that says **RAW**. Click this and copy the URL of the window that loads to your clipboard. You'll need this URL to load into postman in the next steps.

#### Postman 
- If you don't want to mess up your existing workspace create a new one: **Workspaces** in top menu then click **Create Workspace** and select API testing and call it whatever you like.
- Open your workspace (Postman creates a default for you called My Workspace)
- Click Import and paste the URL you copied from GitHub above and select **Postman Collection** on the popup screen as it loads
- Postman will import the API
- Explore the API using the tree on the left side of the main pane.
- To control the display mode, navigate (open) **verizonbadge.badge1mode/data**, **data** until you see **POST Change display mode...**
- Click on **Authorization** and enter the API Key. You'll find the API key in the YAML file on GitHub - copy and paste it replacing the text `{{apiKey}}`
- Click **Body** and replace the text `<long>` with a number between 1 to 4 for the available modes
- Click the Send button. If it works you should see the XML sent for the POST below and a 200 OK HTTP status message
- The other APIs work in the same manner, just ensure you put the key in the "Authorization" section and change the values to allowed values for color and text
