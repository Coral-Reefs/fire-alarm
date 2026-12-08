# Undeaf

Undeaf is a fire-alert prototype for people who may not hear an audible alarm. An ESP32 reads a BME680 environmental sensor and sends its readings to Firebase over Wi-Fi. The Flutter app shows temperature and humidity for each linked sensor. When a sensor reports an alarm while the home screen is monitoring it, the app opens a visual warning and requests a two-second vibration on supported phones.

## Hardware specifications

The pin assignments below come from the [ESP32 sketch](undeaf_sensor/undeaf_sensor.ino).

| Component | Quantity | Connection or specification | Role |
| --- | ---: | --- | --- |
| ESP32 development board | 1 | Wi-Fi, I²C and three digital outputs | Reads the sensor, drives the LEDs and publishes to Firebase Realtime Database |
| BME680 environmental sensor | 1 | I²C address `0x76`, SDA on GPIO 21, SCL on GPIO 22 | Supplies temperature (°C), relative humidity (%) and gas resistance (Ω) |
| Alarm LEDs | 2 | GPIO 4 and GPIO 17, one LED per output | Both toggle together every 500 ms during an alarm |
| Status LED | 1 | GPIO 16 | On during normal operation and off during an alarm |

The repository does not identify the exact ESP32 board, BME680 breakout, power supply or LED resistor values. Check those details against the physical prototype before reproducing the wiring.

## Alarm logic and firmware status

The sketch calculates an alarm when **both** temperature exceeds **50 °C** and gas resistance falls below **10,000 Ω**. Humidity is recorded separately. These thresholds describe the prototype’s software behaviour. Use a certified fire alarm for life safety.

**Known build issue:** The sketch calculates `fire_detected_by_sensor`, but the LED logic and Firebase write use an undeclared variable, `final_fire_status`. For sensor-driven operation, add the following line immediately after the threshold calculation inside `loop()` before compiling.

```cpp
const bool final_fire_status = fire_detected_by_sensor;
```

## Run the project

1. **Configure Firebase.** Create a Realtime Database and enable Anonymous authentication for the ESP32 and Email/Password authentication for the app. Configure database rules for the sensor and user paths below. Point both components at the same Firebase project.
2. **Prepare the sensor.** Open [undeaf_sensor.ino](undeaf_sensor/undeaf_sensor.ino) in the Arduino IDE. Install the ESP32 board package, Adafruit BME680 Library, Adafruit Unified Sensor and the Firebase Arduino Client Library for ESP8266 and ESP32 (`Firebase_ESP_Client.h`). Set your Wi-Fi and Firebase configuration locally, choose a unique sensor ID (`UID`), apply the firmware correction above and upload. The serial monitor runs at **115200 baud**.
3. **Start the Android app.** Use Flutter with a Dart SDK compatible with `^3.6.0`. The Android app targets devices running API 23 or later. From the repository root, run the following with an Android device connected and the FlutterFire CLI configured.

   ```sh
   cd undeaf_app
   flutter pub get
   flutterfire configure
   flutter run
   ```

4. **Link a sensor.** Sign in, open **Sensors** and scan a QR code containing the firmware’s sensor ID as plain text (the sketch defaults to `S0001`). Save the sensor, then open the home screen to see its readings.

To build an installable Android APK, run `flutter build apk --release` from `undeaf_app/`. After a successful build, the file is at `build/app/outputs/flutter-apk/app-release.apk` inside that directory.

## Realtime Database paths

| Path | Contents |
| --- | --- |
| `sensor_data/<sensorId>` | Firmware readings and alarm state: `temperature`, `humidity`, `gas_resistance` and `fire_detected` |
| `users/<userId>/sensors/<sensorId>` | The signed-in user’s link to a sensor |
| `users/<userId>/contacts` | Emergency contacts managed in the app |

The [Flutter app](undeaf_app/) contains the mobile interface and Firebase integration. The [firmware directory](undeaf_sensor/) contains the Arduino sketch.
