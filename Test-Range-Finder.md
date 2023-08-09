```c

// robot sample code
// laser range finder code

// libraries and initialization
#include "Adafruit_VL53L0X.h"
Adafruit_VL53L0X lox = Adafruit_VL53L0X();

void setup() {
  Serial.begin(9600);  // serial for debugging prints

  // initialize the laser range finder
  if (!lox.begin()) {
    Serial.println(F("Failed to boot VL53L0X"));
    while (1)
      ;
  }
}

void loop() {
  VL53L0X_RangingMeasurementData_t measure;

  // read the range finder
  lox.rangingTest(&measure, false);

  // print the range
  if (measure.RangeStatus != 4) {  // phase failures have incorrect data
    Serial.println(measure.RangeMilliMeter);
  } else {
    Serial.println(" out of range ");
  }

  delay(100);
}

```
