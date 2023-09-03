## Adding epdiy as an Arduino library


Please use latest branch, still not merged: **s3_lcd**, since there are the latest updates (soon in master)
Add it as a library navigating to that folder, in mine since I use Linux, is the following:

_/home/martin/Arduino/libraries_ (Depending on your OS this can be different)

There entering by command line, clone the repository:

```
cd /home/martin/Arduino/libraries
git clone https://github.com/vroland/epdiy.git
// Let's switch to our desired branch
git checkout s3_lcd
```

That's it!  Restarting the Arduino IDE you should already have the epdiy library installed and you should see examples. 

BOARD and Config settings:

1. Make sure you have the latest board updates from Espressif. Just open **Boards Manager** and search "Espressif". Then update to the latest version of **ESP32 by Espressif Systems** (At the time of writing this: 2.0.11)
2. If you are using the latest epdiy v7 then you need to use ESP32S3 with PSRAM. And also an additional important setting: Tools -> PSRAM -> OPI PSRAM

### Updating the cache line size to 64 bytes

cd .arduino15/packages/esp32/hardware/esp32/2.0.11/tools/sdk/esp32s3/

Attempt to add this to the sdkconfig editing the file and adding manually:

```
# Comment this line
#CONFIG_ESP32S3_DATA_CACHE_LINE_32B=y 
CONFIG_ESP32S3_DATA_CACHE_LINE_64B=y
CONFIG_ESP32S3_DATA_CACHE_LINE_SIZE=64
```