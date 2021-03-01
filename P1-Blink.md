# P1 Blink
![Breadboard Top View](https://people.rit.edu/cel1369/images/P1Top.jpg)

[Watch it Here!](https://www.youtube.com/watch?v=sp6amvNAQ2M&ab_channel=CarsonLampila)

## Goal:
***
My initial goal for this project was to create an expanded form of Simon Says. In this initial design there would be a 5x2 grid of lights. The game would function primarily like the normal game but have new avenues of increasing difficulty. Initially only the four rightmost lights would be used and as the player succeeded more of the left segments would be unlocked. In addition to this, there would be an additional challenge; lights would be either fully lit or partially lit and players would have to move a switch accordingly when reinputting the correct order of lights. Lights would be selected by using two additional buttons, one to navigate the rows and the other to navigate the columns.

However, this concept went quite poorly, and I started over from scratch. 

In my new concept I built upon one of our previous class projects of utilizing a light detector. My goal was to transfer the data given from the light sensor to light a bulb to the same degree that the room was. Then duplicate that data on to the second light. Users could then increase or decrease the light of that bulb with respect to the light of the room by using a switch to dictate direction and a button press to confirm.

## Discoveries
***
![Old Arduino](https://people.rit.edu/cel1369/images/P1Old.jpg)

In my first project I had finished wiring the breadboard with the lights and controls and began programming. I was able to get each light to work in order and be able to alter the intensity of the light. I then began to program the randomized selection of light. Here I ran into an issue. I would get an error where my device would not be recognized. I tried multiple different cables, ports, PCs, resetting, and disconnecting the Arduino from the breadboard to no avail. Luckily, I had purchased a second Arduino in case something like this happened. I checked over my breadboard again to make sure the wiring was still correct and went out and bought a brand-new cable to ensure that the previous wasn't at fault. I tested the second Arduino before putting it on the breadboard and it worked. I then placed the Arduino on the breadboard and it successfully connected. I then attempted to redownload my code so I could resume working. As soon as the download completed the same error resurfaced on the new Arduino. I went through the same checking process and I was left unable to connect to the first or second Arduino in any way. After this unfortunate circumstance I decided to completely restart once I got a new Arduino to hopefully avoid the same situation from resurfacing.

While making my newest iteration of the project, I made a discovery that when using the DF Robot buttons a constant signal would be sent as long as the button was held, instead of only upon the initial depress. In my program I was only concerned with the initial depress so to remedy this issue I implemented a new Boolean for the code to check before altering the light levels. This variable would start true and would turn false upon the first loop of the depress, then only turn true when the button was released again. By checking for this variable to be true along with depress of the button the light change would only be instigated upon the first button press. Along with this, after the initial goal was met on the project I came to the realization that the user had less interaction then I had desired. To fix this I implemented a secondary bulb where the users could select between the two bulbs with the available switch. By introducing the second changeable bulb alongside the constant room light bulb, users could better personalize and compare the amount of light outputted between their selections and the room's light.

## Final Product:
***
![Breadboard Side View](https://people.rit.edu/cel1369/images/P1Side.jpg)
![Arduino Schematic](https://people.rit.edu/cel1369/images/P1BlinkSchematic.jpg)

In the final iteration of my project I expanded upon my previous goal by adding an additional bulb and button. In this version, the middle bulb is constantly the same light as that in the room as collected from the light detector. The left and right bulb also take in and initially portray the same light of the room. Users can use the switch to select either the left or right bulb, then use the left button to increase the bulb's light by twenty-five percent of the room's current light value, or the right button to decrease the bulb's light by twenty-five percent of the room's current light value. In this design the goal was for the user to be able to make independent iterations of the room's light and have a constant comparison to better perceive the changes they make.

## Code:
***
```
// Pin Consts
// Buttons
const int buttonPin = 15;
const int buttonPin2 = 16;
// Leds
const int ledPinL =  4;
const int ledPin =  3;
const int ledPinR =  2;
// Switch
const int switchPin = 20;
// Light Detector
const int analogInPin = A7;


// States
// Button
int buttonState = 0;      
int buttonState2 = 0;  
// Switch
int switchState = 0;  

// Values
// Sensor
int sensorValue = 0;   
// Left Light
int outputValueL = 0;
// Middle Light
int outputValue = 0;    
// Right Light
int outputValueR = 0;
// Left Change
int changeL = 0;
// Right Change
int changeR = 0;

// Single Use
bool once1 = true;
bool once2 = true;



void setup() {
  // Initialize
  // Leds
  pinMode(ledPinL, OUTPUT);
  pinMode(ledPin, OUTPUT);
  pinMode(ledPinR, OUTPUT);
  // Buttons
  pinMode(buttonPin, INPUT);
  pinMode(buttonPin2, INPUT);
  // Switch
  pinMode(switchPin, INPUT);
  
  // Print
  Serial.begin(9600);
}


void loop() {
  // Read
  // Buttons
  buttonState = digitalRead(buttonPin);
  buttonState2 = digitalRead(buttonPin2);
  // Switch
  switchState = digitalRead(switchPin);
  // Sensor
  sensorValue = analogRead(analogInPin);
  
  // Light Values
  // Center = Transititon Value to 0-255
  outputValue = map(sensorValue, 0, 1023, 0, 255);
  // Left = Center + Left Change
  outputValueL = outputValue + changeL;
  // Right = Center + Right Change
  outputValueR = outputValue + changeR;
  
  // Keep light values between 0-255
  if (outputValueL > 250)
    outputValueL = 255;
  else if (outputValueL < 5)
    outputValueL = 0;
  if (outputValueR > 250)
    outputValueR = 255;
  else if (outputValueR < 5)
    outputValueR = 0;


  // Apply Light Values
  analogWrite(ledPin, outputValue);
  analogWrite(ledPinL, outputValueL);
  analogWrite(ledPinR, outputValueR);
  
  // Left Light
  if (switchState == HIGH) {
    // Print
    Serial.println(outputValueL);
    // Change Light
    changeL += brightness();
  }
  // Right Light
  else {
    // Print
    Serial.println(outputValueR);
    // Change Light
    changeR += brightness();
  }
}


// Determine Change to Light
int brightness() {
  
  // Light Change
  int change = 0;
  
  // If Left Button Pressed + Wasn't pressed consecutively
  if (buttonState == HIGH && once1 == true) {
    // Add to
    change = 1;
    once1 = false;
  }
  // Left Button Released
  else if (buttonState == LOW) {
    once1 = true;
  }
      
  // If Right Button Pressed + Wasn't pressed consecutively
  if (buttonState2 == HIGH && once2 == true) {
    // Subtract from
    change = -1;
    once2 = false;
  }
  // Right Button Released
  else if (buttonState2 == LOW) {
    once2 = true;
  }
  
  // Change brightness by +/- 25% of current room light
  return (change * (outputValue * .25));
}
```

## Sources:
***
* Arduino AnalogInOutSerial