## Epdiy wiki

At the moment the only existing documentation is on [epdiy.readthedocs.io](https://epdiy.readthedocs.io/en/latest/)
Please have a nice read over there. I will research on how to make a sync (if possible) between **readthedocs** and this github Wiki.

* If possible the sync should only overwrite pages with the same name
* Letting us generate special pages with more in deep technical info or test for Boards, Displays, etc. 


### epdiy V7 settings

Branch: [s3_lcd](https://github.com/vroland/epdiy/tree/s3_lcd)
Color experimentation: s3_color_research

**How to build the Firmware**

Make sure to let idf know you will use the S3 target MCU. **IDF required version:** 5. Other lower versions will simply not work.
In Linux I add this after setting the IDF_PATH in .profile

    alias prep_idf="source $IDF_PATH/export.sh"

Then you can simply type **prep_idf** in the console so it calls automatically export.sh and then you can simply type **idf.py** to access the IDF toolchain.

    idf.py set-target esp32s3

Configure the menuconfig selecting the right epdiy driver Board (V7) and the epaper you are testing

    idf.py menuconfig

While there, make sure you enable PSRAM (Octal for this board)

    Component config --> ESP PSRAM  --> Enable SPI-connected RAM --> Config --> QUAD/OCT

    Set RAM clock speed (80MHz clock speed)

    SPI RAM access method (Make RAM allocatable using heap_caps_malloc(..., MALLOC_CAP_SPIRAM))  

Additionally: 

    System Settings --> CPU frequency (240 MHz)

    System Settings --> Cache Config --> Data cache line size (64 Bytes)

WiKi written by [Martin Fasani](https://github.com/martinberlin) & collaborators. Please send your suggestions / technical corrections to martin[AT]cale.es
