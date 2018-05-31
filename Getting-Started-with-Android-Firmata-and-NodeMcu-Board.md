# Setup Arduino IDE

Starting with 1.6.4, Arduino IDE allows installation of third-party platform packages using Boards Manager.

- Install the current upstream Arduino IDE at the 1.8 level or later. The current version is at the [Arduino website](http://www.arduino.cc/en/main/software).

- Start Arduino and open Preferences window.

- Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into Additional Board Manager URLs field. You can add multiple URLs, separating them with commas.

- Open Boards Manager from Tools > Board menu and install esp8266 platform (and don't forget to select your ESP8266 board from Tools > Board menu after installation).

> See <https://github.com/esp8266/Arduino/> for more information.


# Setup NodeMcu

