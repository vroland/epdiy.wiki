```C
// What Color is on top of the DES Color Filter
// This applies only to DES Good-Display epapers. Not tested in any other model 
uint8_t epd_get_panel_color(int x, int y, uint8_t r, uint8_t g, uint8_t b) {
    uint8_t c = (x + (EPD_HEIGHT - y)) % 3;
    switch (c)
    {
    case 0:
      return r; // R
      break;
    case 1:
      return b; // B
      break;    
    default:
      return g; // G
      break;
    }
}

// Pass the x, y and color. It will then let the background under color filter get the right grayscale (WHITE shows color)
void epd_draw_cpixel(int x, int y, uint8_t r, uint8_t g, uint8_t b, uint8_t *framebuffer) {
  // Check rotation and move pixel around if necessary
  Coord_xy coord = _rotate(x, y);
  x = coord.x;
  y = coord.y;

  if (x < 0 || x >= EPD_WIDTH) {
    return;
  }
  if (y < 0 || y >= EPD_HEIGHT) {
    return;
  }
  uint8_t color = epd_get_panel_color(x, y, r, g, b);

  uint8_t *buf_ptr = &framebuffer[y * EPD_WIDTH / 2 + x / 2];
  if (x % 2) {
    *buf_ptr = (*buf_ptr & 0x0F) | (color & 0xF0);
  } else {
    *buf_ptr = (*buf_ptr & 0xF0) | (color >> 4);
  }
}

```

### DEMO 1

```C
 uint8_t color_of = 255;
  /**
   * @brief PATTERN
   * pix1     2    3  X
   *    B     G    R  row:1
   *    G     R    B  row:2
   *    R     B    G  row:3
   */
  for (uint16_t y=1; y<epd_area.height; y++) {
    for (uint16_t x=1; x<epd_area.width; x++) {
      // x, y, r, g, b
      if (y < 560) {
        epd_draw_cpixel(x, y, x/10, color_of, color_of, hl.front_fb);
      } else if (y >= 560 && y < 1120) {
        epd_draw_cpixel(x, y, color_of, x/10, color_of, hl.front_fb);
      } else {
        epd_draw_cpixel(x, y, color_of, color_of, x/10, hl.front_fb);
      }
    }
    vTaskDelay(1);
  }
```

![color off to 0](https://pbs.twimg.com/media/Fw_P9hRXsAYRVgk?format=jpg)

And with color_off=255 (WHITE)

![color off to 0xFF](https://pbs.twimg.com/media/Fw_P9hTXsA4xyK1?format=jpg)


Rendering a JPEG (250 Kb, low quality)

![photo-apparat](https://github.com/vroland/epdiy/assets/2692928/4e1290d7-ba82-4ecd-97e0-af700a297686)
