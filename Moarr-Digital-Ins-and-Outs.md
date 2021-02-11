# Moarr Digital Ins and Outs
![](https://people.rit.edu/cel1369/images/Moarrr.jpg)

## Goal:
***
My goal for this project was to make a basic game that conveyed purpose and controls while only using two lights and two digital inputs. To accomplish this I intended to have the players follow the moving light. One of two lights would randomly light temporarily. Once the light was off players would have to use the switch to select the correct light and press the button to confirm. If the player chooses correctly the lights would blink in confirmation and then a new light would be randomly lit for a short time restarting the cycle.

## Discoveries:
***
While coding this basic game a few issues were found, namely there was limited difficulty leading to very repetitive and uninteresting gameplay. To address this I implemented a ever decreasing duration of time where the correct light was shown. In addition to this I changed the delay between the confirmation blinking and showing the next light into a random range and as the player succeeds the random range would increase. Another issue that was found, but not solved, is the lack of instructions for the player. But unfortunately with only two lights, I could not find a way to effectively convey that. Finally, once the player made a mistake there was no efficient way for the player to reset. To fix this if the player presses the button again while in the loss state where both lights are on there will be a short delay and then the game will reset including the difficulty. 

## Final Product:
***
The final product achieved all goals set forth and expanded upon them with the issues discovered along the way as previously discussed. In the final experience one of the two lights will flash briefly. The player must then move the switch to be in the same direction of the light that blinked then press the button to confirm. This process will then repeat and with each success the duration of the lights blink will decrease and the range of time in which the blink could occur increases. If the player ever reaches a blink duration of 0 or fails both lights will turn on and will remain lit. If the button is then pressed from this state the game and difficulty will restart.

## Code:
***
```
const int switchPin = 2;     // Switch pin
const int buttonPin = 3;     // Button pin
const int ledPin1 =  6;      // LED pin 1
const int ledPin2 =  7;      // LED pin 2

int switchState = 0;         // variable for switch status
int buttonState = 0;         // variable for pushbutton status

// Light variables
int randLight = 0;
int max = 2;
int durDif = 500;
int delDif = 250;


void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin1, OUTPUT);
  pinMode(ledPin2, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(switchPin, INPUT);
  pinMode(buttonPin, INPUT);
  
  // Randomly assign start light
  lightReset();
}

void loop() {
  // read the state of the pushbutton value:
  switchState = digitalRead(switchPin);
  buttonState = digitalRead(buttonPin);

  // If not in loss state
  if (randLight != 2 || durDif <= 0)
  {
    // Blue Light / Switch Right / Button Pressed
    if (buttonState == HIGH && switchState == LOW && randLight == 1)
    {
      result(true);
    }
    // Red Light / Switch Left / Button Pressed
    else if (buttonState == HIGH && switchState == HIGH && randLight == 0)
    {
      result(true);
    }
    // Incorrect
    else if (buttonState == HIGH)
    {
      result(false);
    }
  }
  // Reset from loss state
  else
  {
    delay(2500);
    lightReset();
  }
}


// Randomly assign light and show temporarily
void lightReset() {
  
  // Random 0 or 1
  // 0 = Red (Left)
  // 1 = Blue (Right)
  randLight = random(max);
  
  // Blue
  if (randLight == 0)
  {
    // Show temporarily
    digitalWrite(ledPin1, HIGH);
    digitalWrite(ledPin2, LOW);
    delay(durDif);  
    // Hide
    digitalWrite(ledPin1, LOW);
  }
  // Red
  else
  {
    // Show temporarily
    digitalWrite(ledPin1, LOW);
    digitalWrite(ledPin2, HIGH);
    delay(durDif); 
    // Hide
    digitalWrite(ledPin2, LOW);
  }
}


// Player choice result
void result(bool win) {
  
  // Blink to signify choice being made
  for (int i = 0; i <= 3; i++) 
  {
    digitalWrite(ledPin1, HIGH);
    digitalWrite(ledPin2, HIGH);
    delay(50);  
    digitalWrite(ledPin1, LOW);
    digitalWrite(ledPin2, LOW);
    delay(50); 
  }
    
  // If wrong
  if (!win)
  {
    // Turn on lights and set to loss state
    digitalWrite(ledPin1, HIGH);
    digitalWrite(ledPin2, HIGH);
    durDif = 500;
    delDif = 250;
    randLight = 2;
  }
  // If correct
  else
  { 
    // Reset to new light
    int tempDelay = random(delDif);
    delay(tempDelay + 100);
    // Decrease duration of light and increase range of appearence time
    durDif -= 25;
    delDif += 25;
    lightReset();
  }
}
```

## Sources:
***
* Arduino Button
* Arduino Blink
