
```c

// robot example code
// use a timer based interrupt to do velocity control
// must use the library manager to install the RPI_PICO_TimmerInterrupt library

// motor pin definitions
int LEFTSPEED = 19;  // speed pin for motor A
int LEFTDIR = 18;    // direction pin for motor A
int RIGHTSPEED = 17;  // speed pin for motor B
int RIGHTDIR = 16;    // direction pin for motor B

// motor encoder definitions
#include "pio_encoder.h"
PioEncoder encLeft(12);
PioEncoder encRight(14);

// variables shared between loop() and interrupt function
volatile float desiredLeftVelocity = 0;
volatile float desiredRightVelocity = 0;
volatile float KP = 0.1;  // how hard to try to follow the desired velocity

// These define's must be placed at the beginning before #include "TimerInterrupt_Generic.h"
// _TIMERINTERRUPT_LOGLEVEL_ from 0 to 4
// Don't define _TIMERINTERRUPT_LOGLEVEL_ > 0. Only for special ISR debugging only. Can hang the system.
#define TIMER_INTERRUPT_DEBUG 0
#define _TIMERINTERRUPT_LOGLEVEL_ 4

// Can be included as many times as necessary, without `Multiple Definitions` Linker Error
#include "RPi_Pico_TimerInterrupt.h"

// this function is called 100 times per second
bool TimerHandler0(struct repeating_timer *t) {
  static float prevLeftAngle = 0;
  static float prevRightAngle = 0;
  static int leftDuty = 0;
  static int rightDuty = 0;

  float leftAngle, leftVelocity;
  float rightAngle, rightVelocity;

  // calculate the motor angles
  encoderCountLeft = encLeft.getCount();
  encoderCountRight = encRight.getCount();
  leftAngle = encoderCountLeft * 360.0 / (2*1920.0);
  rightAngle = encoderCountRight * 360.0 / (2*1920).0;

  // calculate the motor velocities (to do: filter for smoothness)
  leftVelocity = (leftAngle - prevLeftAngle) / 0.01;
  rightVelocity = (rightAngle - prevRightAngle) / 0.01;
  Serial.print(leftVelocity);
  Serial.print(" ");
  Serial.println(rightVelocity);
  // remember the position for next time (needed for velocity calculation)
  prevLeftAngle = leftAngle;
  prevRightAngle = rightAngle;

  // calculate error in velocity
  float leftVelocityError = desiredLeftVelocity - leftVelocity;
  float rightVelocityError = desiredRightVelocity - rightVelocity;

  // if the velocity error is 0, then continue to use the duty cycle
  // else change the duty cycle accordingly
  int leftDutyChange = KP * leftVelocityError;
  leftDuty += leftDutyChange;
  if (leftDuty < 0) {
    leftDuty = 0;
  }
  if (leftDuty > 255) {
    leftDuty = 255;
  }
  // to do: negative velocities
  analogWrite(leftPWM, leftDuty);
  digitalWrite(leftDIR, HIGH);

  int rightDutyChange = KP * rightVelocityError;
  rightDuty += rightDutyChange;
  if (rightDuty < 0) {
    rightDuty = 0;
  }
  if (rightDuty > 255) {
    rightDuty = 255;
  }
  analogWrite(rightPWM, rightDuty);
  digitalWrite(rightDIR, LOW);

  return true;
} // end of interrupt function

// Init RPI_PICO_Timer, can use any from 0-15 pseudo-hardware timers
RPI_PICO_Timer ITimer0(0);

void setup() {
  Serial.begin(9600);

  // init motor pins
  pinMode(LEFTSPEED, OUTPUT);
  pinMode(LEFTDIR, OUTPUT);
  digitalWrite(LEFTDIR, LOW);
  analogWrite(LEFTSPEED, 0);
  pinMode(RIGHTSPEED, OUTPUT);
  pinMode(RIGHTDIR, OUTPUT);
  digitalWrite(RIGHTDIR, LOW);
  analogWrite(RIGHTSPEED, 0);

  // init motor encoders
  encLeft.begin();
  encRight.begin();

  // Interval in microsecs
  if (ITimer0.attachInterruptInterval(10 * 1000, TimerHandler0)) {
    Serial.print(F("Starting ITimer0 OK, millis() = "));
    Serial.println(millis());
  } else {
    Serial.println(F("Can't set ITimer0. Select another freq. or timer"));
  }
}

void loop() {
  // set the desired velocity and the interrupt function makes it happen
  desiredLeftVelocity = 0;
  desiredRightVelocity = 0;
  delay(1000);

  desiredLeftVelocity = 200;
  desiredRightVelocity = 200;
  delay(1500);

  desiredLeftVelocity = 600;
  desiredRightVelocity = 600;
  delay(1500);
}


```