**Arduino to Thingspeak**

In this repo, I am using DHT11 temperature and moisture sensor as our input device for fetching number and send to Thingspeak by Arduino. As your own practice, you could use heart - rate sensor or any sensor for that, we just need to tweak a part of our scripts. I will make a demonstration for that later. 

Now, let's continue to learn how to send data via GET http-request. 

First, please download this repository as zip from Github page.
[download page](https://github.com/skyrockprojects/IOToThingSpeak)

Second, extract all files. In those files you will see 2 C++ files and 1 Arduino script file. 

---folder
* ESP8266.cpp
* ESP8266.h
* IoToSpeak.ino

You can ignore those two C++ and header files, I will describe those files later. It was modified from esp8266 library and add a function for simple GET request. Yes, it's an Arduino library. You can add them into Arduino library, but here we just open the IoToSpeak.ino by Arduino IDE and those two files will be also included.

In the main script, you will see

```arduino
#include "ESP8266.h"
const char *SSID     = "SkyrockProjects2"; // the wifi name
const char *PASSWORD = "rememberable"; // the wifi passwd

SoftwareSerial mySerial(10, 11); 
//SoftwareSerial pins for MEGA/Uno. For other boards see: https://www.arduino.cc/en/Reference/SoftwareSerial

ESP8266 wifi(mySerial);
```
We define mySerial as our SoftwareSerial for ESP8266 module, so we are able to use the on-board serail to see something in the console and talk to the ESP8266 module in the same time. Than we define and inital ESP8266, after this, we are ready to make the module online and take the step further. 

I am using adafruit library for sensor, the complete code as below

```arduino
//define for sensor
#include <Adafruit_Sensor.h>
#include <DHT.h>
#include <DHT_U.h>
#define DHTPIN            2         // Pin which is connected to the DHT sensor.
#define DHTTYPE           DHT11     // DHT 11 
DHT_Unified dht(DHTPIN, DHTTYPE);
uint32_t delayMS;

//customize esp8266 lib
#include "ESP8266.h"
const char *SSID     = "SkyrockProjects2";
const char *PASSWORD = "rememberable";

SoftwareSerial mySerial(10, 11); //SoftwareSerial pins for MEGA/Uno. For other boards see: https://www.arduino.cc/en/Reference/SoftwareSerial

ESP8266 wifi(mySerial); 

float temp;
float humi;

void setup(void)
{
  //Start Serial Monitor at any BaudRate
  Serial.begin(57600);
  Serial.println("Begin");
  //sensor init
  dht.begin();
  Serial.println("Sensor init");
  sensor_t sensor;

  dht.temperature().getSensor(&sensor);
  dht.humidity().getSensor(&sensor);

  delayMS = sensor.min_delay / 1000;
  //check wifi status
  if (!wifi.init(SSID, PASSWORD))
  {
    Serial.println("Wifi Init failed. Check configuration.");
    while (true) ; // loop eternally
  }
}


void loop(void)
{   

    // Delay between measurements.
   delay(delayMS);
   sensors_event_t event;  
  dht.temperature().getEvent(&event);
  if (isnan(event.temperature)) {
    Serial.println("Error reading temperature!");
  }
  else {
    Serial.print("Temperature: ");
    Serial.print(event.temperature);
    temp = event.temperature;
    Serial.println(" *C");
  }
  // Get humidity event and print its value.
  dht.humidity().getEvent(&event);
  if (isnan(event.relative_humidity)) {
    Serial.println("Error reading humidity!");
  }
  else {
    Serial.print("Humidity: ");
    Serial.print(event.relative_humidity);
    humi = event.relative_humidity;
    Serial.println("%");
  } 
    
    //Serial.println(temp);
    //Serial.println(humi);
    
    char result_a[5] = "";
    char result_b[5] = "";
    Serial.println("Sending Request");
    //send request httpGet(char* temp) -- temp will be sensor variable    
    wifi.httpGet(dtostrf(temp, 3, 2, result_a));// you can add second parameter into function

    delay(10000);
}

```
We use the pre-build fuction "httpGet(char)" to pass sensor value into ESP8266 script and this will do the job for us to send value to Thingspeak

```cpp
wifi.httpGet(dtostrf(temp, 3, 2, result_a));
```

* dtostrf() will convert the value as char for cpp fuction. 

How about the GET url of Thingspeak? Where should we setup that?

Now let's have a look this code in the ESP8266.cpp

```cpp
int ESP8266::httpGet(char* temp)
{
  //char* request =  "GET /update?api_key=SK197NMLSHUNN6YL&field1=90\r\n";

  char* head = "GET /update?api_key=SK197NMLSHUNN6YL&field1=";
  char* tail = "\r\n";
  char* request = (char *) malloc(1+strlen(head)+strlen(temp)+strlen(tail));
  strcpy(request, head);
  strcat(request, temp);
  strcat(request, tail);
  
  Serial.println(request);
  
  if (createTCP("api.thingspeak.com", 80))
  {
    Serial.println(F("create tcp - OK"));
  }
  else
  {
    Serial.println(F("create tcp - ERROR"));
    return "";
  }

  if (!sendSingle(request))
  {
    Serial.print(F("not sent"));
    //return "";
  }

  int len = recvSingle(m_responseBuffer, MAX_BUFFER_SIZE);
  Serial.println((char*)m_responseBuffer);


  return len;
}
```

the line
```
char* head = "GET /update?api_key=SK197NMLSHUNN6YL&field1=";
```
We setup our request type and basic parameters with correct url address.

```
char* tail = "\r\n";
```

```
char* request = (char *) malloc(1+strlen(head)+strlen(temp)+strlen(tail));
```





