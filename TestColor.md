```c

// robot example code
// test the color sensor, write the value to the oled display

// libraries and setup for the display
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#define SCREEN_WIDTH 128     // OLED display width, in pixels
#define SCREEN_HEIGHT 32     // OLED display height, in pixels
#define OLED_RESET -1        // Reset pin # (or -1 if sharing Arduino reset pin)
#define SCREEN_ADDRESS 0x3C  ///< See datasheet for Address; 0x3D for 128x64, 0x3C for 128x32
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

void setup() {
  Serial.begin(9600);  // turn on serial for debugging

  // initialize the display
  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println(F("SSD1306 allocation failed"));
    for (;;)
      ;  // if the screen doesn't work get stuck here, check wiring
  }

  // Clear the display
  display.clearDisplay();
  display.display();
}

void loop() {
  display.clearDisplay();
  display.setTextSize(1);               // Normal 1:1 pixel scale
  display.setTextColor(SSD1306_WHITE);  // Draw white text
  display.setCursor(0, 0);              // Start at top-left corner

  int colorValue = analogRead(A0);  // read the voltage from pin A0, will get 0 to 1023
  display.print(colorValue);        // print the value of i
  display.setCursor(0, 10);         // move the cursor down
  if (colorValue > 200) {
    display.print("W");
  } else {
    display.print("B");
  }
  display.display();  // update the display
  delay(100);         // some delay so the code doesn't run too fast
}


```