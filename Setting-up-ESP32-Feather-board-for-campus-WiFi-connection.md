In this tutorial page, you will learn about how to configure Arduino IDE and your laptop for programming Adafruit HUZZAH32 (ESP32 Feather board) and connecting it to the campus WiFi.


* Step 1: Select the matched version of USB driver (http://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) for your laptop.

* Step 2: Download the latest released version of Arduino IDE (https://www.arduino.cc/en/Main/Software) 

* Step 3: Launch Arduino IDE, go to menu "Preferences" then add this string to "Additional Board Manager URLs": "https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md" (More info on this https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md[here].) Click OK. 

* Step 4: Still in the Arduino IDE, go to menu "Tools -> Board -> Boards Manager", search for "esp32", install "esp32 by Espressif Systems (version 1.0.2)".

* Step 5: Use the following Arduino code to obtain the board's MAC address. The device's MAC address will be printed in the serial monitor. Record the MAC address for later manual WiFi registration. Upload the code to the board, open Serial Monitor, and then hit the 'reset' button on the board. Make sure you set the baud rate in Serial Monitor to `115200`.

```
#include <WiFi.h>

void setup(){
  Serial.begin(115200);

  WiFi.mode(WIFI_STA);

  Serial.println(WiFi.macAddress());
}

void loop(){}
```        

After you upload the code, open the Serial Monitor, and then hit 'reset' on the board, you should get something like this printed out in Serial Monitor.

```
rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:1
load:0x3fff0018,len:4
load:0x3fff001c,len:1044
load:0x40078000,len:8896
load:0x40080400,len:5816
entry 0x400806ac
Device MAC address:3C:71:BF:7D:58:10
```

* Step 6: Go to manual Wifi registration of wireless devices (https://itconnect.uw.edu/connect/uw-networks/campus-wi-fi/manual-wifi-reg/). Fill out the form (http://register.wifi.uw.edu/guest/mac_create.php) with the recorded MAC address (note that the form must be opened with the campus WiFi).

* Step 7: Use the following Arduino code to get the board connected to the campus WiFi. 

```
#include <WiFi.h>

// WiFi related
const char* ssid = "University of Washington";
const char* password =  "";

void setup(){
  Serial.begin(115200);
  delay(10);

  // We start by connecting to a WiFi network
  Serial.println();
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  // the network is successfully connected
  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

void loop(){}
```        

* Step 8: Upload the code in Step 6 to the board and check if the board is connected to the campus WiFi. Note that press the reset button on the board to start a new session in the serial monitor. If successful, the device's IP address should be shown in the serial monitor (see the example below).

        Connecting to University of Washington
        .
        WiFi connected
        IP address:
        10.19.40.19

Now the board is connected to the campus WiFi and ready for all your creative IoT applications!