
```c

// robot sample code
// test the motors

int ASPEED = 19;   // speed pin for motor A
int ADIR = 18;  // direction pin for motor A
int BSPEED = 17;  // speed pin for motor B
int BDIR = 16;    // direction pin for motor B

void setup() {
  Serial.begin(9600);  // serial USB port for debugging print
  // setup motor pins, motors initially off
  pinMode(ASPEED, OUTPUT);
  pinMode(ADIR, OUTPUT);
  digitalWrite(ADIR, LOW);
  analogWrite(ASPEED, 0);
  pinMode(BSPEED, OUTPUT);
  pinMode(BDIR, OUTPUT);
  digitalWrite(BDIR, LOW);
  analogWrite(BSPEED, 0);
}

void loop() {
  // turn off the motors
  digitalWrite(ADIR, LOW);
  analogWrite(ASPEED, 0);
  digitalWrite(BDIR, LOW);
  analogWrite(BSPEED, 0);
  delay(2000);  // 2 second delay

  // turn on both motors forward
  digitalWrite(ADIR, LOW);
  analogWrite(ASPEED, 255);
  digitalWrite(BDIR, LOW);
  analogWrite(BSPEED, 255);
  delay(2000);  // 2 second delay

  // turn on both motors backward
  digitalWrite(ADIR, HIGH);
  analogWrite(ASPEED, 255);
  digitalWrite(BDIR, HIGH);
  analogWrite(BSPEED, 255);
  delay(2000);  // 2 second delay

  // slight turn left
  digitalWrite(ADIR, LOW);
  analogWrite(ASPEED, 255);
  digitalWrite(BDIR, LOW);
  analogWrite(BSPEED, 0);
  delay(2000);  // 2 second delay

  // slight turn right
  digitalWrite(ADIR, LOW);
  analogWrite(ASPEED, 0);
  digitalWrite(BDIR, LOW);
  analogWrite(BSPEED, 255);
  delay(2000);  // 2 second delay

  // hard turn left
  digitalWrite(ADIR, LOW);
  analogWrite(ASPEED, 255);
  digitalWrite(BDIR, HIGH);
  analogWrite(BSPEED, 255);
  delay(2000);  // 2 second delay

  // hard turn right
  digitalWrite(ADIR, HIGH);
  analogWrite(ASPEED, 255);
  digitalWrite(BDIR, LOW);
  analogWrite(BSPEED, 255);
  delay(2000);  // 2 second delay
}

```