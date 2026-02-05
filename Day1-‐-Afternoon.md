# Tasks Accomplished
* Installing Arduino IDE on macOS
* Installing M5Stack board support
* Running a simple button example on the M5Core device

This is written for beginners and works well for lab manuals, workshops, or coursework.

1. Installing Arduino IDE on macOS
Step 1: Download Arduino IDE

Open a web browser and go to:
https://www.arduino.cc/en/software
Under Arduino IDE, download Arduino IDE for macOS.

Choose Intel or Apple Silicon (M1/M2/M3) based on your Mac.


If prompted for a donation, you can select “Just Download”.


Step 2: Install Arduino IDE

Open the downloaded .dmg file.
Drag the Arduino IDE icon into the Applications folder.
Open Arduino IDE from Applications.
If macOS shows a security warning:

Go to System Settings → Privacy & Security
Click Open Anyway



✅ Arduino IDE is now installed.

2. Installing M5Stack Board Support in Arduino IDE
M5Stack devices use ESP32, which requires additional board definitions.

Step 3: Install ESP32 Board Package

Open Arduino IDE
Go to:
Arduino IDE → Settings (or Preferences)


In Additional Boards Manager URLs, add:
https://espressif.github.io/arduino-esp32/package_esp32_index.json

(If there is already a URL, separate entries using a comma.)
Click OK


Step 4: Install ESP32 Boards

Go to:
Tools → Board → Boards Manager


Search for ESP32
Install “esp32 by Espressif Systems”
Wait until installation completes


Step 5: Install M5Stack Library

Open:
Sketch → Include Library → Manage Libraries


Search for M5Stack
Install the library named “M5Stack”

This includes support for M5Core display, buttons, speaker, etc.




Step 6: Select the M5Core Board

Connect the M5Core device to your Mac using a USB‑C cable
In Arduino IDE:
Tools → Board → ESP32 Arduino → M5Stack-Core-ESP32


Select the correct port:
Tools → Port → /dev/cu.usbserial (or similar)



✅ Board setup is complete.

3. Running a Simple Button Code on M5Core
The M5Core has three built‑in buttons:

Button A (left)
Button B (center)
Button C (right)

We will detect button presses and show messages on the screen.

Step 7: Simple Button Example Code
Copy and paste the code below into a new Arduino sketch:
```
#include <M5Stack.h>

void setup() {
  M5.begin();
  M5.Lcd.setTextSize(2);
  M5.Lcd.setCursor(10, 40);
  M5.Lcd.println("Press a button");
}

void loop() {
  M5.update();   // Update button states

  if (M5.BtnA.wasPressed()) {
    M5.Lcd.fillScreen(BLACK);
    M5.Lcd.setCursor(10, 40);
    M5.Lcd.println("Button A Pressed");
  }

  if (M5.BtnB.wasPressed()) {
    M5.Lcd.fillScreen(BLACK);
    M5.Lcd.setCursor(10, 40);
    M5.Lcd.println("Button B Pressed");
  }

  if (M5.BtnC.wasPressed()) {
    M5.Lcd.fillScreen(BLACK);
    M5.Lcd.setCursor(10, 40);
    M5.Lcd.println("Button C Pressed");
  }
}
```

Step 8: Upload the Code

Click ✅ Verify
Click ➡️ Upload
If upload doesn’t start automatically:

Hold the power button on M5Core briefly and try again




Step 9: Test the Buttons

Press Button A, B, or C
The screen will display which button was pressed

✅ Your M5Core is now running a button-based application.

Summary

Arduino IDE provides a simple development environment on macOS
ESP32 and M5Stack libraries enable development for M5Core devices
Button handling uses M5.update() and BtnX.wasPressed()
This is a foundation for creating menus, controls, and user interfaces

Screenshots of Implementation/Execution of the code

Caption: Screenshot showing serial output of Euler Angles

![alt](https://github.com/venki666/aimldemo/blob/main/Day2/results/euler_uart_serial_output_ss.png)

<img src="https://github.com/venki666/aimldemo/blob/main/Day2/results/euler_uart_serial_output_ss.png" alt="Euler Serial" style="width:320; height:280;">

<img src="https://github.com/venki666/aimldemo/blob/main/Day2/results/euler_uart_serial_plot_ss.png" alt="Euler Plot" style="width:50%; height:auto;">

