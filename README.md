# ESP32 CAN Bus Kernel Driver

## Project Overview
This project aims to develop a Linux kernel module that allows an ESP32-based CAN adapter to communicate with Linux through a standard SocketCAN network interface (`can0`). The system uses an ESP32 with a CAN transceiver to receive and transmit CAN frames, while a custom Linux kernel driver handles communication between the USB serial interface and SocketCAN.

## Main Components
- **ESP32 Firmware:** Handles CAN communication using the TWAI controller.
- **Linux Kernel Module:** Implements the TTY line discipline and registers a CAN network device.
- **Serial Protocol:** Transfers CAN frames and status information between the ESP32 and Linux.
- **User-Space Applications:** Monitor, display and analyze CAN traffic.

## Technologies
- C / C++
- Python
- Linux Kernel Modules
- SocketCAN
- ESP32 / TWAI
- USB Serial
- Git and GitHub

## Project Status
Currently in the preparation and environment setup phase.
