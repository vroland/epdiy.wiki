This is my personal page for testing V7 16 bit data bus capable board. 

I currently have only a 10.1 inch e-paper display DES full color large 2232x1680, [GDEW101C01](https://www.good-display.com/product/385.html)

This are my settings for:
https://github.com/vroland/epdiy/blob/s3_lcd/src/epd_driver/board/epd_board_s3_prototype.c

```C
    /* 16 bus_width settings */
     LcdEpdConfig_t config = {
        .pixel_clock = 8 * 1000 * 1000,
        .ckv_high_time = 30,
        .line_front_porch = 4,
        .le_high_time = 4,
        .bus_width = 16,
        .bus = lcd_config,
    };
```

Sending this buffer statistics. Note that I'm just drawing the dragon so it's not using the whole display:

I (11686) epdiy: calculating diff..
I (12766) epdiy: highlevel diff area: x: 0, y: 0, w: 1200, h: 825
I (12766) epdiy: starting update, phases: 30
Actual draw took 2232ms.

Also this is a color epaper so it has a Color filter on top that is not being used at all. 

Hence we will just see a grayscale image, till we figure out how to add Color, as a setting in EPDiy component. 
In order to do that I will take as a master reference, the work of [Wenting Zhang who worked with DES color displays](https://github.com/zephray/NekoInk/wiki/Understanding-color-screens), and I consider as a master professor both in Hardware and Software understanding how things work. Big hats off and respect to him and EPDiy for opening the doors to test 16-bit displays. This will open so many possibilities!


This notes are written by EPDiy collaborator Martin Fasani.

Thanks a lot Valentin for the opportunity of testing this **awesome Hardware**