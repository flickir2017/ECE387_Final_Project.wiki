     //#include <Adafruit_ATParser.h>
//#include <Adafruit_BLE.h>
//#include <Adafruit_BLEBattery.h>
//#include <Adafruit_BLEEddystone.h>
//#include <Adafruit_BLEGatt.h>
//#include <Adafruit_BLEMIDI.h>
//#include <Adafruit_BluefruitLE_SPI.h>
//#include <Adafruit_BluefruitLE_UART.h>

#include <DS3231.h>
#include <Wire.h>

#include <Arduino.h>
#include "BluefruitConfig.h"

//#define FACTORYRESET_ENABLE 0

DS3231 rtc(SDA,SCL); //Initialize DS3231 using Arduino SDA and SCL pins
//#if not defined (_VARIANT_ARDUINO_DUE_X_) && not defined (_VARIANT_ARDUINO_ZERO_)
//  #include <SoftwareSerial.h>
//#endif

//SoftwareSerial bluefruitSS = SoftwareSerial(BLUEFRUIT_SWUART_TXD_PIN, BLUEFRUIT_SWUART_RXD_PIN);

//Adafruit_BluefruitLE_UART ble(bluefruitSS, BLUEFRUIT_UART_MODE_PIN,
    //                  BLUEFRUIT_UART_CTS_PIN, BLUEFRUIT_UART_RTS_PIN);

int counter = 0; //Count the number of times an interrupt is triggered
int moistureVal =0;
int pCounter =0;
int analogPin=3; //Pin to read in analog value of soil sensor
byte interruptPin = 2; //Interrupt pin for the moisture sensor
byte fallingInterrupt = 3; //Interrupt pin to activate pump
int ledON = 5;
int pumpOn = 6; //Digital output pin that activates BJT so pump turns on
int lightSensor =1;
int dimHours = 0;

void setup() {
pinMode(pumpOn, OUTPUT);
pinMode(ledON, OUTPUT);
pinMode(lightSensor, INPUT);

attachInterrupt(digitalPinToInterrupt(2), count, RISING); //Interrupt pins
attachInterrupt(digitalPinToInterrupt(3), pump, FALLING);
Serial.begin(9600);
rtc.begin(); //Initialize clock
rtc.setOutput(OUTPUT_SQW); //Tell clock to output square wave to pins 2 and 3
rtc.setSQWRate(SQW_RATE_1); //Square wave frequency is equal to one
//ble.begin(); Bluetooth initialization that did not work
//rtc.setTime(4,22,0); //Set time of clock

}

void loop() {
}

void pump(){
  int clkVal = digitalRead(interruptPin); //Read the clock value of the interrupt pin
  int action = 0;
  if(pCounter == 10){ //This value is arbitrary and is for testing
  int pump = analogRead(analogPin);
  if(pump < 300){ //Action required for the pump to water the plant
    action = 1;
  }else if(pump >= 300){ //Action for the pump not to water
    action =2;
  }
  switch(action){
    case 1:
    digitalWrite(6, HIGH); //Activate the transistor to allow pump to turn on
    if(clkVal ==0){//Turn on LED to notify user that the pump is running
      digitalWrite(ledON,HIGH);
      pCounter++;
    }
    break;
    case 2: //Pump does not need water, therefore keep pump off.
    digitalWrite(6, LOW);
    digitalWrite(ledON,LOW);
    pCounter++; //Append pCounter
    break;
    default: //Natural state is for the pump to be off
    digitalWrite(6,LOW);
    digitalWrite(ledON,LOW);
    pCounter++;
  }
 
  }else if(pCounter ==20){ //Arbitrary value, in this case, pumps for 10 seconds
    pCounter = 0;
    digitalWrite(6, LOW);
    if(analogRead(lightSensor)> 500){
      Serial.println("Need more light!");
      dimHours++;
      Serial.println("Hours of dim light: " + dimHours);
    }
    digitalWrite(ledON,LOW);
    
  }else pCounter++; //Count once per interrupt
}
void count(){
  int clkVal = digitalRead(interruptPin);
  int analogValue = analogRead(analogPin);
  if(counter == 9){ //Output value every 10 seconds (index 0)
    moistureVal = analogRead(analogPin);
    Serial.print("Moisture Value: ");
    Serial.println(moistureVal);
    Serial.println(rtc.getTimeStr(FORMAT_SHORT)); //Output realtime from clock
    counter++;
  }else if(counter == 10){
    counter = 0; //Reset to zero, this is arbitrary and can be set to anything
  }else
    counter++;
  
}
