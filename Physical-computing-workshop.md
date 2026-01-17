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

### Programme
In this example we will start using external libraries, such OneWire.h and DallasTemperature.h. So please make sure you have installed those libraries before compiling the code.

You can have access to the most updated version of the code [here](https://github.com/snowykiwi/ESP32_Workshop/tree/main/DS18B20_Test).

    /*
     * DS18B20 / 1-Wire digital temperature sensor Test!
     * 
     * This scketch show how to get temperature data from a DS18B20 sensor connected to the microcontroller.
     * 
     * You can use and modify this program under your own responsability
     * 
     * by Adrian Gallardo, Cristian Orrego
     * CEAZA
     * 
     * May 2024
     */
    #include <OneWire.h>              // Communication protocol (1-Wire) used by the sensor
    #include <DallasTemperature.h>    // Temperature sensor controller library
    
    const int oneWireBus = 16;     // GPIO where the DS18B20 is connected to
    const int DS18B20_VCC_PIN = 17;
    const int DS18B20_GND_PIN = 5;
    
    OneWire oneWire(oneWireBus);  // Setup a oneWire instance to communicate with any OneWire devices
    DallasTemperature sensors(&oneWire);  // Pass our oneWire reference to Dallas Temperature sensor 
    
    
    
    void setup() {
      delay(100);   // to avoid initial random crash on ESP32 microontroller
    
      // powering temerature sensor from IO pins (not ideal)
      pinMode(DS18B20_VCC_PIN,OUTPUT);
      digitalWrite(DS18B20_VCC_PIN,HIGH);
      pinMode(DS18B20_GND_PIN,OUTPUT);
      digitalWrite(DS18B20_GND_PIN,LOW);
      delay(100);
      
      Serial.begin(115200);
      while(!Serial){}
      Serial.println("\nDS-18B20 Temperature Sensor Test!");
      Serial.println("----------------------------------\n");
    
      // Start the DS18B20 sensor
      sensors.begin();
    }
    
    
    
    void loop() {
      sensors.requestTemperatures();  // Get data from sensor
      
      float temperatureC = sensors.getTempCByIndex(0);    // put celsius temperature data on temperatureC variable
      
      Serial.print(temperatureC);     // Show temperature value by serial
      Serial.println("*C");
      
      delay(5000);                    // wait 5 seg. 
    
      // and start again the loop...
    }

After compiling this code and uploading it to the microcontroller, you should see the temperature data in °C updates every 5 seconds in the serial monitor.

<img width="844" height="559" alt="image" src="https://github.com/user-attachments/assets/329285cc-03a2-4898-98e4-b96cf80940d0" />

## 4. OLED display module
In previous experiments, if you are not connected via a computer, you will not be able to view the temperature data. In such situations, a small and straightforward display is sufficient to address this challenge. In this example, we'll connect an OLED display to our system and then display temperature data on it.

# Wiring
<img width="1131" height="1038" alt="image" src="https://github.com/user-attachments/assets/ad4ee087-bbdf-4eb1-9d8f-3f985f1dcc2d" />

This program uses more external libraries such Wire.h, Adafruit_GFX.h, Adafruit_SSD1306.h, OneWire.h and DallasTemperature.h. Make sure you already have installed these libraries before compiling the code.

You can find the most up to date code [here](https://github.com/snowykiwi/ESP32_Workshop/tree/main/Thermometer_workshop_project).

     /*
     * Digital Thermometer 
     * 
     * This code is an exampleto show you how to made a single thermometer with: 
     * - ESP32 development module
     * - LED with its resistance for 3.3V operation
     * - 0.91 Inch OLED Display I2C SSD1306 Chip 128 x 32 resolution
     * - DS18B20 digital 1-wire temperature sensor
     * 
     * 
     * You can use and modify this code under your own responsibility
     * 
     * by Adrian Gallardo, Cristian Orrego
     * CEAZA
     * March 2024
     */
    #include <Wire.h>                 // communication protocol with OLED module
    #include <Adafruit_GFX.h>         // OLED graphics
    #include <Adafruit_SSD1306.h>     // OLED driver
    #include <OneWire.h>              // communication protocol with temperature sensor
    #include <DallasTemperature.h>    // temperature sensor driver
    
    
    //****************************************************************************************
    // Global variables and constants definitions
    //****************************************************************************************
    const int oneWireBus = 16;        // GPIO where the DS18B20 is connected to
    const int LED_PIN = 2;            // GPIO where the LED is connected to
    float oldTemp;                    // previous temperature measurement used for field display clean
    const int LED_GND_PIN = 15;
    const int DS18B20_VCC_PIN = 17;
    const int DS18B20_GND_PIN = 5;
    const int OLED_VCC_PIN = 19;
    const int OLED_GND_PIN = 18;
    
    
    //****************************************************************************************
    // OLED module definitions
    //****************************************************************************************
    #define SCREEN_WIDTH 128 // OLED display width, in pixels
    #define SCREEN_HEIGHT 32 // OLED display height, in pixels
    
    // Declaration for an SSD1306 display connected to I2C (SDA, SCL pins)
    #define OLED_RESET     -1 // Reset pin # (or -1 if sharing Arduino reset pin)
    Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
    
    
    
    //****************************************************************************************
    // DS18B20 Temperature sensor definitions
    //****************************************************************************************
    OneWire oneWire(oneWireBus);          // Setup a oneWire instance to communicate with any OneWire devices
    DallasTemperature sensors(&oneWire);  // Pass our oneWire reference to Dallas Temperature sensor 
    
    
    
    //****************************************************************************************
    // program Functions
    //****************************************************************************************
    float readTemp(void){
      digitalWrite(LED_PIN,HIGH);         // Turn on the LED diring temperature reading
      sensors.requestTemperatures();      // Request temperature from sensor
      float temperatureC = sensors.getTempCByIndex(0);  // pass temperature data to a float variable
      digitalWrite(LED_PIN,LOW);          // Turn off the LED
      return temperatureC;                // return temperature data to end the function
    }
    
    
    void updateDisplay(float inData){
      // delete previous data field on display
      display.setCursor(0,15);
      display.setTextSize(2);
      display.setTextColor(SSD1306_BLACK);
      display.print(oldTemp);
      display.print(" ");
      display.write(0xF8);
      display.print("C");
    
      // write new data on display
      display.setCursor(0,15);
      display.setTextColor(SSD1306_WHITE);
      display.print(inData);
      display.print(" ");
      display.write(0xF8);
      display.print("C");
    
      // show updates on screen
      display.display();
    }
    
    
    
    
    //****************************************************************************************
    // Program begin (this part of the program its executed only one time at the beginning)
    //****************************************************************************************
    void setup() {
      delay(100);           // to avoid ESP32 crash on start
    
      // powering devices from IO pins (not ideal)
      pinMode(LED_GND_PIN,OUTPUT); digitalWrite(LED_GND_PIN,LOW);
      pinMode(DS18B20_VCC_PIN,OUTPUT); digitalWrite(DS18B20_VCC_PIN,HIGH);
      pinMode(DS18B20_GND_PIN,OUTPUT); digitalWrite(DS18B20_GND_PIN,LOW);
      pinMode(OLED_VCC_PIN,OUTPUT); digitalWrite(OLED_VCC_PIN,HIGH);
      pinMode(OLED_GND_PIN,OUTPUT); digitalWrite(OLED_GND_PIN,LOW);
      delay(100);  
    
      Serial.begin(115200); // Enable serial communication with the host computer
      while(!Serial){}
      Serial.println("OLED display Test!");
      
      // Start the OLED module
      if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { // Address 0x3C for 128x32 OLED module
        Serial.println(F("SSD1306 allocation failed"));
        while(true) {}  // If there is a problem with the OLED module, then the program stop forever
      }
      display.cp437(true);
      display.clearDisplay();
      display.setTextSize(1);             // Normal 1:1 pixel scale
      display.setTextColor(SSD1306_WHITE);        // Draw white text
      display.setCursor(0,0);             // Start at top-left corner
      display.println(F("Temperature"));
      display.display();
    
    
      // Start the DS18B20 sensor
      sensors.begin();
    
      // Set controller pin for LED
      pinMode(LED_PIN,OUTPUT); digitalWrite(LED_PIN,LOW);
    }
    
    
    
    //****************************************************************************************
    // Main Loop
    //****************************************************************************************
    void loop() {
      float newTemp = readTemp();     // update temperature data
      
      updateDisplay(newTemp);         // update data on OLED module
      Serial.print(newTemp);Serial.println("*C");   // update data by serial communcation
      
      oldTemp = newTemp;              // update oldTemp varialbe
      delay(5000);                    // wait until next loop cicle
      
      // and start the loop again...
    }

Congratulations! At this point you have made your own digital thermometer. 
<img width="360" height="481" alt="Screenshot 2026-01-17 at 14 54 21" src="https://github.com/user-attachments/assets/97909be5-0487-4b3d-b225-0ef6d904db77" />

## 5. IoT device
For the final example we're going to connect our thermometer to the internet! You will need a 2.4GHz Wifi network with internet access. Then we will transmit our data to an IoT platform called Thingspeak. On said application you can chose if you allow public or private data view when you connect to the platform.

# Wiring
The wiring used for this example is the same as for example 4.

# Programme
This programme its more advanced than previous examples, which means the code its also much longer. Its necessary to install the following libraries before uploading the programme: 

*     Wire.h
*     Adafruit_GFX.h
*     Adafruit_SSD1306.h
*     OneWire.h
*     DallasTemperature.h
*     WiFiManager.h
*     WiFi.h
In order to "simplify" the readability of the code, it's been split into three parts, or three code files called:

*     Thermometer_workshop_thingspeak.ino
*     oled.h
*     secretData.h
Those three files must be in the same folder as the main code to work properly.

The most recent versions of the first two of these code files are available [here](https://github.com/snowykiwi/ESP32_Workshop/tree/main/Thermometer_workshop_thingspeak).

Main Code     Thermometer_workshop_thingspeak.ino

    /*
     * Digital IoT Thermometer 
     * 
     * This code is an exampleto show you how to connect your DIY thermometer to internet: 
     * - ESP32 development module
     * - LED with its resistance for 3.3V operation
     * - 0.91 Inch OLED Display I2C SSD1306 Chip 128 x 32 resolution
     * - DS18B20 digital 1-wire temperature sensor
     * 
     * You will need to create a thinkspeak account on https://thingspeak.com/
     * or post your data on an existing channel.
     * 
     * 
     * You can use and modify this code under your own responsibility
     * 
     * by Adrian Gallardo, Cristian Orrego
     * CEAZA
     * March 2024
     */
    #define TS_ENABLE_SSL // For HTTPS SSL connection
     
    #include <Wire.h>                 // communication protocol with OLED module
    #include <Adafruit_GFX.h>         // OLED graphics
    #include <Adafruit_SSD1306.h>     // OLED driver
    #include <OneWire.h>              // communication protocol with temperature sensor
    #include <DallasTemperature.h>    // temperature sensor driver
    #include <WiFiManager.h>          // Wifi network manager
    #include <WiFi.h>
    #include "ThingSpeak.h"
    #include "oled.h"                 // graphics
    #include "secretData.h"
    
    WiFiClient  client;
    
    
    //****************************************************************************************
    // Global variables and constants definitions
    //****************************************************************************************
    const int oneWireBus = 16;        // GPIO where the DS18B20 is connected to
    const int LED_PIN = 2;            // GPIO where the LED is connected to
    const int BUTTON_PIN = 0;
    const unsigned long myChannelNumber = MY_SECRET_CHANNEL_ID;
    const char * myWriteAPIKey = MY_SECRET_API_KEY;
    float oldTemp;                    // previous temperature measurement used for field display clean
    unsigned long stamp = millis();
    const unsigned long samplingPeriod = 5000;
    unsigned long thingSpeakStamp = millis();
    const unsigned long thingSpeakPeriod = 60000;
    bool lastWifiStatus = false;
    bool buttonStatus = false;
    int timeout = 120; // seconds to run for
    const int LED_GND_PIN = 15;
    const int DS18B20_VCC_PIN = 17;
    const int DS18B20_GND_PIN = 5;
    const int OLED_VCC_PIN = 19;
    const int OLED_GND_PIN = 18;
    
    
    //****************************************************************************************
    // OLED module definitions
    //****************************************************************************************
    #define SCREEN_WIDTH 128 // OLED display width, in pixels
    #define SCREEN_HEIGHT 32 // OLED display height, in pixels
    
    // Declaration for an SSD1306 display connected to I2C (SDA, SCL pins)
    #define OLED_RESET     -1 // Reset pin # (or -1 if sharing Arduino reset pin)
    Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
    
    
    
    //****************************************************************************************
    // DS18B20 Temperature sensor definitions
    //****************************************************************************************
    OneWire oneWire(oneWireBus);          // Setup a oneWire instance to communicate with any OneWire devices
    DallasTemperature sensors(&oneWire);  // Pass our oneWire reference to Dallas Temperature sensor 
    
    
    //****************************************************************************************
    // wifi manager class
    //****************************************************************************************
    WiFiManager wm;
    
    
    //****************************************************************************************
    // program Functions
    //****************************************************************************************
    void IRAM_ATTR ISR() {
        detachInterrupt(BUTTON_PIN);
        Serial.println("Button!");
        buttonStatus = true;
        delay(100);
    }
    
    
    
    float readTemp(void){
      digitalWrite(LED_PIN,HIGH);         // Turn on the LED diring temperature reading
      sensors.requestTemperatures();      // Request temperature from sensor
      float temperatureC = sensors.getTempCByIndex(0);  // pass temperature data to a float variable
      digitalWrite(LED_PIN,LOW);          // Turn off the LED
      return temperatureC;                // return temperature data to end the function
    }
    
    
    void updateDisplay(float inData){
      // delete previous data field on display
      display.setCursor(0,15);
      display.setTextSize(2);
      display.setTextColor(SSD1306_BLACK);
      display.print(oldTemp);
      display.print(" ");
      display.write(0xF8);
      display.print("C");
    
      // write new data on display
      display.setCursor(0,15);
      display.setTextColor(SSD1306_WHITE);
      display.print(inData);
      display.print(" ");
      display.write(0xF8);
      display.print("C");
    
      // show updates on screen
      display.display();
    }
    
    
    void ActiveWaitMs(unsigned long delayMsTime, float number){
      while(millis() - stamp < delayMsTime){
        wm.process();
    
        // action when Boot button is pushed
        if(buttonStatus){       
          buttonStatus = false;
          wm.resetSettings();      // delete wifi settings
          delay(1000);             // wait 1 second
          ESP.restart();           // restart the device without wifi settings
          delay(1000);             // just in case
        }
    
        // action when Wifi is connected
        if ( WiFi.status() == WL_CONNECTED ){
          if(!lastWifiStatus){
            display.drawBitmap(108, 0, wifiDisable, 20, 17, BLACK);
            display.drawBitmap(109, 0, wifiEnable, 18, 17, WHITE);
            display.display();
            Serial.println("WIFI connected");
            lastWifiStatus = true;
          }
    
          // Thingseap update timer
          if(millis() - thingSpeakStamp > thingSpeakPeriod){
            thingSpeakStamp = millis();
            
            // Write to ThingSpeak. There are up to 8 fields in a channel, allowing you to store up to 8 different
            // pieces of information in a channel.  Here, we write to field 1.
            int x = ThingSpeak.writeField(myChannelNumber, 1, number, myWriteAPIKey);
            if(x == 200){
              Serial.println("Channel update successful.");
            }else{
              Serial.println("Problem updating channel. HTTP error code " + String(x));
            }
            
          }
        }else{
          // action wen wifi is disconnected
          if(lastWifiStatus){
            display.drawBitmap(109, 0, wifiEnable, 18, 17, BLACK);
            display.drawBitmap(108, 0, wifiDisable, 20, 17, WHITE);
            display.display();
            Serial.println("WIFI connection lost!");
            lastWifiStatus = false;
          }
        }
    
        
      }
      stamp = millis();
    }
    
    
    
    
    
    
    
    
    //****************************************************************************************
    // Program begin (this part of the program its executed only one time at the beginning)
    //****************************************************************************************
    void setup() {
      delay(100);           // to avoid ESP32 crash on start
    
      // powering devices from IO pins (not ideal)
      pinMode(LED_GND_PIN,OUTPUT); digitalWrite(LED_GND_PIN,LOW);
      pinMode(DS18B20_VCC_PIN,OUTPUT); digitalWrite(DS18B20_VCC_PIN,HIGH);
      pinMode(DS18B20_GND_PIN,OUTPUT); digitalWrite(DS18B20_GND_PIN,LOW);
      pinMode(OLED_VCC_PIN,OUTPUT); digitalWrite(OLED_VCC_PIN,HIGH);
      pinMode(OLED_GND_PIN,OUTPUT); digitalWrite(OLED_GND_PIN,LOW);
      delay(100);  
    
      Serial.begin(115200); // Enable serial communication with the host computer
      while(!Serial){}
      Serial.println("IoT Device Test!");
      
      // Start the OLED module
      if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { // Address 0x3C for 128x32 OLED module
        Serial.println(F("SSD1306 allocation failed"));
        while(true) {}  // If there is a problem with the OLED module, then the program stop forever
      }
      display.cp437(true);
      display.clearDisplay();
      display.setTextSize(1);             // Normal 1:1 pixel scale
      display.setTextColor(SSD1306_WHITE);        // Draw white text
      display.setCursor(0,0);             // Start at top-left corner
      display.println(F("Temperature"));
      display.drawBitmap(108, 0, wifiDisable, 20, 17, WHITE);
      display.display();
    
    
      // Start the DS18B20 sensor
      sensors.begin();
    
      // Set controller pin for LED
      pinMode(LED_PIN,OUTPUT); digitalWrite(LED_PIN,LOW);
    
      pinMode(BUTTON_PIN,INPUT);
    
    
    
      // Wifi manager start
      WiFi.mode(WIFI_STA); // explicitly set mode, esp defaults to STA+AP
      ThingSpeak.begin(client);  // Initialize ThingSpeak
      bool res;
      wm.setConfigPortalBlocking(false);  // allows the program continue running paralel to wifi manager
      //automatically connect using saved credentials if they exist
      //If connection fails it starts an access point with the specified name
      res = wm.autoConnect(); // auto generated AP name from chipid
      if(!res) {
            Serial.println("Failed to connect");
        } 
        else {
            //if you get here you have connected to the WiFi    
            Serial.println("connected...yeey :)");
            display.drawBitmap(108, 0, wifiDisable, 20, 17, BLACK);
            display.drawBitmap(109, 0, wifiEnable, 18, 17, WHITE);
            display.display();
            //lastWifiStatus = true;
        }
    
    
        attachInterrupt(BUTTON_PIN, ISR, FALLING);
    }
    
    
    
    //****************************************************************************************
    // Main Loop
    //****************************************************************************************
    void loop() {
      float newTemp;            // float variable to store new temperature data
      newTemp = readTemp();     // update temperature data
      wm.process();             // update wifi manager status
      
      updateDisplay(newTemp);                       // update temperature data on OLED module
      Serial.print(newTemp);Serial.println("*C");   // update temperature data by serial communcation 
      
      
      oldTemp = newTemp;              // update oldTemp varialbe
      ActiveWaitMs(samplingPeriod, newTemp);   // wait meanwhile updating wifi manager
      // and start the loop again...
    }
     
Graphics code     oled.h

    const unsigned char wifiDisable [51] PROGMEM = {
      // 'wifi_wrng, 20x17px
      //display.drawBitmap(108, 0, wifiDisable, 20, 17, WHITE);
      0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x07, 0xfc, 0x00, 0x1c, 0x03, 0x00, 0x31, 0xf8, 0xc0, 0x67, 
      0x1e, 0x60, 0x7c, 0x03, 0xc0, 0x13, 0xf9, 0x80, 0x06, 0x0e, 0x00, 0x06, 0xf6, 0x80, 0x03, 0xbc, 
      0x80, 0x00, 0x08, 0x80, 0x00, 0xe0, 0x80, 0x00, 0xe0, 0x00, 0x00, 0xe0, 0x80, 0x00, 0x00, 0x00, 
      0x00, 0x00, 0x00
    };
    
    const unsigned char wifiEnable [51] PROGMEM = {
      // 'wifi_en, 18x17px
      //display.drawBitmap(109, 0, wifiEnable, 18, 17, WHITE);
      0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x07, 0xf0, 0x00, 0x1f, 0xfc, 0x00, 0x7c, 0x1f, 0x00, 0xf0, 
      0x07, 0x80, 0xc3, 0xe1, 0x80, 0x0f, 0xf8, 0x00, 0x1e, 0x3c, 0x00, 0x18, 0x0c, 0x00, 0x11, 0xc4, 
      0x00, 0x03, 0xe0, 0x00, 0x03, 0xe0, 0x00, 0x03, 0xe0, 0x00, 0x01, 0xc0, 0x00, 0x00, 0x00, 0x00, 
      0x00, 0x00, 0x00
    };

To post your data on Thinkspeak you must sign up and create a new channel. Then you will have two credentials, your user ID credential (also called APIKey) and your Channel ID. In the file secretData.h you must include your IDs.

    #define MY_SECRET_CHANNEL_ID // write your channel id number here!
    #define MY_SECRET_API_KEY    // write your API Key here between " "

# Operation

When you have programmed your device, you should configure the wifi network. For that you must first turn on your device and if it didn't find a network that fit with any available networks, then it will automatically start a wifi web server where you can connect by any wifi device.

<img width="1080" height="2312" alt="image" src="https://github.com/user-attachments/assets/a37af7f5-86cb-4963-b9fb-6c8f34913a15" />

If your device does not automatically recognise the sign in portal, you can go to a web navigator and then to address 192.168.4.1. Then, click on "Configure WiFi".

<img width="1080" height="2312" alt="image" src="https://github.com/user-attachments/assets/773a68c3-0116-4ae4-b70d-3dabac0f68a8" />

Then, you select the 2.4GHz WiFi network to connect, add the password and then, click on "Save" and your device will try to connect to configured network. If there is a problem during the connection, it will start the captive web portal for a new configuration again. 

<img width="1080" height="2312" alt="image" src="https://github.com/user-attachments/assets/560a521a-23ec-4d91-b4b5-b6950345ffa5" />

If it's connected successfully, the configuration will be automatically stored and every time the device is turned on, it will try to connect to the configured network.

If your device is already connected to a network and you need to delete its configurations, you only need to push the "Boot" button embedded on the development board.

Finally, your data should be available on Thingspeak.

<img width="861" height="730" alt="image" src="https://github.com/user-attachments/assets/506bbb91-9679-431b-a215-77112e73062b" />


