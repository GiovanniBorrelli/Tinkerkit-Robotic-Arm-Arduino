# Tinkerkit Robotic Arm, controlled with a joystick over MQTT

A Tinkerkit Braccio robotic arm controlled wirelessly with a joystick shield. The joystick publishes its position over Wi-Fi to an MQTT broker, and the arm subscribes to those commands and moves its servos.

<!-- VIDEO PLACEHOLDER: drag the .mp4 into the GitHub README editor and paste the generated link here -->

### [Demo video](https://youtu.be/SsF9PYF7wmU?si=mi13qGpdg2bXiItm)

https://github.com/user-attachments/assets/19c7b427-b88e-4f5f-9663-7f37d7053773

## How it works

- **Joystick** (`Script/Joystick/`): reads the two analog axes and publishes the values to the MQTT topic `joystickCommands`.
- **Arm** (`Script/Braccio/`): connects to the same broker, subscribes to `joystickCommands`, and drives the Braccio servos from the received values.
- **Camera** (`Script/Camera/`, `HtmlCamera/`): an ESP32-CAM streams video over HTTP on port 81. `HtmlCamera/CameraStream.htm` shows the stream in a browser.

## Hardware

- Tinkerkit Braccio robotic arm
- Arduino board with Wi-Fi (WiFiNINA) for the arm
- Joystick shield with an ESP32 for the controller
- ESP32-CAM for the video stream (optional)
- 3D-printed cases for the ESP32 and the joystick

## Libraries

- [PubSubClient](https://github.com/knolleary/pubsubclient) (MQTT)
- WiFiNINA or WiFi (depending on the board)
- Braccio (Arduino library for the Tinkerkit arm)
- Servo

## Setup

1. Run an MQTT broker on your local network, for example [Mosquitto](https://mosquitto.org/).
2. In each sketch folder (`Script/Braccio/`, `Script/Joystick/`, `Script/Camera/`), copy `secrets.example.h` to `secrets.h` and fill in your Wi-Fi name, password and the broker's IP. `secrets.h` is git-ignored and must not be committed.
3. Flash `Script/Braccio/Braccio.ino` to the arm and `Script/Joystick/Joystick.ino` to the joystick. Flash `Script/Camera/Camera.ino` to the ESP32-CAM if you use it.
4. Power on the devices. They connect to Wi-Fi and to the broker on startup.

The camera uses a fixed IP (`192.168.1.200`) and the broker is set to `192.168.1.21` in the example configuration. Change these to match your network.

### Team Members

- [Lorenzo Scorzelli](https://github.com/revolt234)
- [Giovanni Borrelli](https://github.com/GiovanniBorrelli)
