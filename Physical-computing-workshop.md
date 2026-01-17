This wiki is modified from a workshop originally created by Centro de Estudios Avanzados en Zonas Áridas (CEAZA) [Adrian Gallardo and Cristian Orrego].

Have you ever pondered the feasibility of crafting a brand-new automated electronic device from scratch? Picture a device adept at executing both singular and repetitive tasks, such as conducting precise, long-term measurements.

When your research necessitates exacting measurement standards, Physical Computing offers a solution.

Thanks to the burgeoning maker community in electronics, this process is increasingly accessible. Today, crafting a prototype for an automated electronic device resembles assembling blocks—a matter of acquiring inexpensive modules from online vendors or specialised scientific-grade sensors and integrating each component into your system. Subsequently, you script the program to dictate the actions of your newly minted device.

# Goals
This page serves as a comprehensive guide to effectively crafting a digital thermometer using affordable electronic modules. By the end of the journey, you'll have your very own temperature sensor linked to the internet, transmitting data seamlessly.

The primary objective of this tutorial is to illustrate the concept of Physical Computing within scientific contexts and foster connections between bespoke electronic devices and diverse fields of study or employment.

Within this wiki, you'll find all the necessary information to make your personalised thermometer variant.

# Requirements
To conduct this workshop successfully, several key elements are necessary, including:

* Computer ready to program our device, you can find details [here](https://github.com/adgallardoa/ESP32_Workshop/wiki/Preparing-Arduino-for-ESP32).
* ESP32 development board with its USB cable.
* DS18B20 temperature sensor.
* 1-Wire driver module.
* OLED(I2C) - 0.91 Inch 128X32 Display Module.
* Connection wires.
* Access to internet by a 2.4GHz WiFi network.

We will also use some external libraries during this workshop. Please install follow libraries on your Arduino IDE software:

* Wire.h (built-In arduino IDE)
* Adafruit_GFX.h (by Adafruit)
* Adafruit_SSD1306.h (by Adafruit)
* OneWire.h (by Jim Studt...)
* DallasTemperature.h (by Miles Burton...)
* WiFiManager.h (by tzapu)
* WiFi.h (built-In arduino IDE)

# Let's get started
## 1. Hello World!

The most basic program you can carry-out is to control the status of an LED (on - off).

### Wiring
In this initial experiment, you have two options for controlling the embedded LED on the development board. You can either manipulate the LED without connecting anything else to the board, or you can opt to connect an external LED along with a resistor network for control.

If you select the first option, your board is ready for programming. However, it's important to note that the embedded LED is linked to GPIO2 of the microcontroller, and this connection cannot be altered.

Alternatively, if you choose to connect an external LED with a resistor, you'll need to designate an available GPIO on the microcontroller. In this case, the recommendation is to utilise GPIO2 to maintain consistency across both scenarios and facilitate the use of the same code example.

Below is the wiring schematic for your reference:
<img width="861" height="525" alt="image" src="https://github.com/user-attachments/assets/e352aca6-b740-4547-8067-a5ec4d03748b" />

### Programme
The most up to date version of this code can be found [here](https://github.com/snowykiwi/ESP32_Workshop/tree/main/LED_TEST).

    /*
     * LED Test
     * 
     * This sketch shows how to control an LED connected to a microcontroller pin
     * You must take a warness with the current you will drain from the pin.
     * It must be < 10mA to avoid permanently damage the microcontroller.
     * 
     * You can use and modify this code under your own responsability 
     * 
     * by Adrian Gallardo, Cristian Orrego
     * CEAZA
     * March 2024
     */
    
    const int LED_PIN = 2;        // GPIO where the LED is connected to
    const int LED_GND_PIN = 15;
    
    void setup() {
      pinMode(LED_PIN,OUTPUT);    // set pin as digital output (can be at 0V or 3.3V depending on the program)
      digitalWrite(LED_PIN,LOW);  // set pin at 0V output
      pinMode(LED_GND_PIN,OUTPUT);
      digitalWrite(LED_GND_PIN,LOW);
    }
    
    void loop() {
      digitalWrite(LED_PIN,HIGH); // set LED pin at 3.3V (LED ON)
      delay(500);
      digitalWrite(LED_PIN,LOW);  // set LED pin at 0V (LED OFF)
      delay(500);
    }
    
If your code works well, then your LED should be blinking at 1Hz (i.e. one time per second).

## 2. Serial communications
Learn how to communicate the development board with your computer by a serial channel.

# Wiring
If you're using the ESP32 development board it is not necessary to use any other wiring other than the USB cable.

# Programme 
    
    /*
     * Serial communication test!
     * --------------------------
     * 
     * This sketch show you how to enable and transmit text
     * by serial port to your computer.
     * 
     * you can use and modify this code under your own responsibility
     * 
     * by Adrian Gallardo, Cristian Orrego, CEAZA
     * March 2024.
     */
    
    void setup() {
      // this code runs only one time when the program starts
      
      delay(100);   // avoid random cpu crash at beginning of the program.
    
      Serial.begin(115200);   // enable serial communication with computer at 115200 Baud
      Serial.println("Board serial COM Test!");
    
    }
    
    void loop() {
      // put your main code here, to run repeatedly:
    
    }

## 3. Temperature sensor
You have the option to connect various types of sensors to your development board. In this workshop, we'll be connecting a digital temperature sensor, specifically the DS18B20 model. This sensor comes factory-calibrated and requires only a pull-up resistor as an external component.

### Wiring 
To simplify the wiring process, we've replaced the pull-up resistor with a module that already includes the resistor.

The sensor's data wire may appear either white or yellow; however, both colors serve the same function.

For this experiment, we'll connect the data wire to GPIO16 on the development board, which is sometimes labeled as RX2.

Please refer to the diagram below for the correct wiring configuration.

<img width="1203" height="621" alt="image" src="https://github.com/user-attachments/assets/8abf5f6e-883b-4ba3-9f73-8cb462811948" />

