This tutorial shows you how to prepare your Arduino IDE for the ESP32 development board.

First things first!

Remember to download and install Arduino IDE on your computer before starting from [Arduino oficial site](https://www.arduino.cc/en/software).

If you feel more comfortable with Video tutorials, there are a lot available on YouTube. Check out a recommended video if you need a place to start [here](https://youtu.be/CD8VJl27n94?feature=shared) which was made by [@MAINFRAME](https://www.youtube.com/@mainframesys).

# Add ESP32 board source to Arduino IDE

1. Open Arduino IDE and go to "File" > "Preferences"

2. In the Additional board URL Manager add: 

* https://dl.espressif.com/dl/package_esp32_index.json

3. Click "OK"

# Install ESP32 modules on Arduino IDE
1. Click on "Tools" > "Board:..." > "Board Manager"

2. Write "ESP32" in the search bar and click on install "esp32" by "Espressif Systems"

The manager will start to install the boards on the IDE.

# Select ESP32 board

1. Go to "Tools" > "Board:..." > "ESP32 Arduino" > "ESP32 Bev Module"

Your Arduino IDE is now ready to connect to ESP32 devices!

