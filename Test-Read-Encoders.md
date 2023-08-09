
```c

// robot test code
// read position and velocity from two motors

#include "pio_encoder.h"

PioEncoder encA(12); // motor encoder wires, blue and green, must be sequential
PioEncoder encB(14);
float prevAangle = 0;  // previous angles to use in velocity calc
float prevBangle = 0;
int delayTime = 10;  // 10mS = 100 Hz

void setup() {
  encA.begin();
  encB.begin();
  //encB.flip(); // use this if you want the encoder to go the other way

  Serial.begin(9600);
}

void loop() {
  // read the encoder values and convert to angle
  int motorAcount = encA.getCount();
  float motorAangle = motorAangle * 360 / (2 * 1920);
  int motorBcount = encB.getCount();
  float motorBangle = motorBangle * 360 / (2 * 1920);

  // calculate velocity
  float motorAvel = (motorAangle - prevAangle) / delayTime;
  float motorBvel = (motorBangle - prevBangle) / delayTime;
  // remember angle for the next loop
  prevAangle = motorAangle;
  prevBangle = motorBangle;

  // print the velocities
  Serial.print("A vel = ");
  Serial.print(motorAvel);
  Serial.print(" B vel = ");
  Serial.println(motorBvel);

  delay(delayTime);
}



```