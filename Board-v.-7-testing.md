In this page will try to document my tests with EPDiy V7 16 bit data bus capable board (s3_lcd branch)

I currently have only a 10.1 inch e-paper display DES full color large 2232x1680, [GDEW101C01](https://www.good-display.com/product/385.html)

This are my settings for:
src/epd_driver/board/epd_board_s3_prototype.c

```C
    /* 16 bus_width settings */
     LcdEpdConfig_t config = {
        .pixel_clock = 6 * 1000 * 1000,
        .ckv_high_time = 30,
        .line_front_porch = 4,
        .le_high_time = 4,
        .bus_width = 16,
        .bus = lcd_config,
    };
// up to 8 MHz pixel_clock seems to work but sometimes it hangs
```

Sending this buffer statistics. Note that I'm just drawing the dragon so it's not using the whole display:

```
epdiy: calculating diff..
epdiy: highlevel diff area: x: 0, y: 0, w: 1200, h: 825
epdiy: starting update, phases: 30
Actual draw took 2232ms.
```

Also this is a color epaper so it has a Color filter on top that is not being used at all. 

Hence we will just see a grayscale image, till we figure out how to add Color, as a setting in EPDiy component. 
In order to do that I will take as a master reference, the work of [Wenting Zhang who worked with DES color displays](https://github.com/zephray/NekoInk/wiki/Understanding-color-screens), and I consider as a master professor both in Hardware and Software understanding how things work. Big hats off and respect to him and EPDiy for opening the doors to test 16-bit displays. This will open so many possibilities!

### Testing displays with a color filter pattern

![BGR color filter](https://github.com/vroland/epdiy/assets/2692928/a6e773ab-9c9a-494f-9f96-26f0983e234b)

This is my very basic test just to see how colors are made:

```C
void color_test() {
  EpdRect epd_area = {
      .x = 0,
      .y = 0,
      .width = EPD_WIDTH,
      .height = EPD_HEIGHT
  };

  uint8_t color = 0;
  /**
   * @brief PATTERN
   * pix1     2    3  X
   *    B     G    R  row:1
   *    G     R    B  row:2
   *    R     B    G  row:3
   */
  uint8_t advance_y = 1;
  uint8_t advance_x = 1;
  int color_on = 255;
  int color_of = 0;

  for (uint16_t y=1; y<epd_area.height; y++) {

    for (uint16_t x=1; x<500; x++) {
      color = 0;
      if (advance_y == 1) {
        switch (advance_x)
        {
        case 1:
          /* R */
          color = color_on;
          break;
        case 2:
          /* B */
          color = color_of;
          break;
        case 3:
          /* G */
          color = color_on;
          break;
        }
      } else if (advance_y == 2) {
        switch (advance_x)
        {
        case 1:
          /* B */
          color = color_of;
          break;
        case 2:
          /* G */
          color = color_on;
          break;
        case 3:
          /* R */
          color = color_on;
          break;
        }
      } else {
        switch (advance_x)
        {
        case 1:
          /* G */
          color = color_on;
          break;
        case 2:
          /* R */
          color = color_on;
          break;
        case 3:
          /* B */
          color = color_of;
          break;
        }  
      }
      advance_x++;
      if (advance_x ==4)  advance_x=1;

      epd_draw_pixel(x, y, color, hl.front_fb);
    }
    advance_y++;
    if (advance_y ==4)  advance_y=1;
    vTaskDelay(1);
  }

  epd_poweron();
  // Color test
  
  enum EpdDrawError _err = epd_hl_update_screen(&hl, MODE_GC16, temperature);
  epd_poweroff();
}
```

Results of trying R and G colors on in [this tweet](https://twitter.com/martinfasani/status/1661140532285050880)

This notes are written by EPDiy collaborator Martin Fasani.

Thanks a lot Valentin for designing and giving me the opportunity to test this **awesome Hardware**