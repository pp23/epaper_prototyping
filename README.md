## Waveshare 7.3inch ePaper (E) 6 Color E-Ink 

Code to test the [Waveshare 7.3inch 6-Color E-Ink-Display (E)](https://de.aliexpress.com/item/1005007425980099.html?spm=a2g0o.order_list.order_list_main.174.24cb5c5fQXmz9n&gatewayAdapt=glo2deu).
The adapter board to connect the display via SPI to an ESP32 got unfortunately destroyed because of an damaged power supply. Luckily, only the voltage regulator of the board got damaged, but not the display itself.

Since the multi-color displays use a 50-pin FPC cable, only specific adapter modules could be used. Most of the offered adapter modules on AliExpress support the common 24-pins FPC cables. I found these affordable 50-pin FPC adapters:

* [DESPI-C73](https://openelab.io/de/products/7-3-inch-4-inch-e-paper-hat-adapter-board?omnisendContactID=691e1ffd0f78b34f838b4da7&utm_campaign=automation%3A+Review+Request+%2867c556542f7208efdcb9095c%29&utm_content=67c556552f7208efdcb9095d&utm_medium=email&utm_source=omnisend)
* [DESPI-C73](https://www.laskakit.cz/en/good-display-despi-c73-univerzalni-spi-e-paper-adapter/)
* [LaskaKit SPI adapter for 7.3" e-Paper color display](https://www.laskakit.cz/en/laskakit-spi-adapter-pro-7-3--e-paper-barevny-displej/)

### Hardware

* [Waveshare 7.3inch 6-Color E-Ink-Display (E)](https://de.aliexpress.com/item/1005007425980099.html?spm=a2g0o.order_list.order_list_main.174.24cb5c5fQXmz9n&gatewayAdapt=glo2deu)
* [DESPI-C73](https://openelab.io/de/products/7-3-inch-4-inch-e-paper-hat-adapter-board?omnisendContactID=691e1ffd0f78b34f838b4da7&utm_campaign=automation%3A+Review+Request+%2867c556542f7208efdcb9095c%29&utm_content=67c556552f7208efdcb9095d&utm_medium=email&utm_source=omnisend)
* [ESP32-C6](https://de.aliexpress.com/item/1005007399157637.html?spm=a2g0o.order_list.order_list_main.369.24cb5c5fQXmz9n&gatewayAdapt=glo2deu)

### Software

* Arduino-CLI with [GxEPD2-lib](https://github.com/ZinggJM/GxEPD2/tree/master)

### Setup

#### Software

```bash
# install esp32 libs
arduino-cli core install esp32:esp32
# install GxEPD2 lib
arduino-cli lib install GxEPD2
```

#### Wiring

(According to comments in [GxEPD2_display_selection_added.h](./GxEPD2_display_selection_added.h))

The table below shows how to connect the display module to the ESP32 using SPI.

| DESPI-C73      | ESP32C6 Pin      |
|----------------|------------------|
| BUSY           | GPIO 4           |
| RES            | GPIO 0           |
| D/C            | GPIO 2           |
| CS             | SS (GPIO 5)      |
| SCK            | SCK (GPIO 18)    |
| SDI            | MOSI (GPIO 23)   |
| GND            | GND              |
| 3.3V           | 3.3V             |

### Compile & Upload

```bash
# compile
arduino-cli compile --fqbn esp32:esp32:esp32c6 --verbose
# upload
arduino-cli upload --fqbn esp32:esp32:esp32c6 --port /dev/ttyACM0
```
