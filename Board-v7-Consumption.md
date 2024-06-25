This measurements where taken using Nordic PPK2 and an epdiy v7 board connected to a 9.7” panel (8 bits parallel, Resolution: 1200x825, 33 pins FPC)

**Dragon example**

Here we can see just the display being cleaned: _epd_fullclear()_ and the dragon framebuffer being refreshed in MODE_GC16

![dragon_4V](https://github.com/vroland/epdiy/assets/2692928/59ba214e-eed5-493e-b860-f4f1d2f7fa8b)

**www-image example**

A higher consumption one since uses Wi-Fi. In this image you can see ESP32-S3 downloading a [JPG image](https://github.com/vroland/epdiy/tree/main/examples/www-image)

![epdiy_wifi_jpeg](https://github.com/vroland/epdiy/assets/2692928/7bb010bf-0ff4-4203-a300-ea26d96d3c57)
Resulting in this image displayed:
![16 grays CAT](https://github.com/vroland/epdiy/assets/2692928/00a6b675-6ac0-451e-8dbd-d7c3d70962f4)

Note: The time and consumption could be reduced using HTTP without SSL if you don't need the communication to be encrypted.

