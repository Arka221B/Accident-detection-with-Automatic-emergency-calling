\# Accident Detection with Automatic Emergency Calling

This project detects vehicle accidents in real-time and automatically sends emergency alerts using GSM and GPS modules. The system continuously monitors vehicle motion using an accelerometer and triggers an alarm and location-based SMS alert to predefined contacts when abnormal acceleration or impact is detected.

\## Project Overview

Accidents often occur in remote areas where immediate assistance is delayed. This system is designed to detect accidents automatically using sensors and send location details through GSM and GPS modules to emergency services or family members.

Additionally, the system integrates a buzzer and LCD display for real-time status updates and alerts, ensuring both user awareness and external notification.

\## Components Used

| Component | Description |

|-----------|-------------|

| Arduino Nano | Central microcontroller that processes sensor data and controls communication modules. |

| Accelerometer (GY-61) | Detects sudden changes in acceleration that indicate a crash or rollover. |

| GPS Module (NEO-6M) | Provides real-time latitude and longitude coordinates of the vehicle. |

| GSM Module (SIM800L) | Sends SMS alerts to predefined contacts with the vehicle's GPS location. |

| 16x2 LCD Display (I2C) | Displays system status and location details. |

| Buzzer | Emits sound alerts upon accident detection. |

| Push Button | Used to reset or acknowledge system alerts. |

| Battery (3.7V Li-ion) | Provides portable power supply. |

| Resistors and Jump Wires | For connections and circuit stability. |

\## Tech Stack

| Category | Tools / Technologies |

|----------|---------------------|

| Microcontroller Programming | Arduino IDE (C/C++) |

| Hardware Communication | UART (Serial Communication) |

| Sensor Data Handling | Analog and Digital Signal Processing |

| Alert System | GSM Communication using AT Commands |

| Display Interface | I2C Communication Protocol |

\## Working Principle

\*\*Detection:\*\*

The accelerometer continuously monitors the X, Y, and Z axis acceleration.

When a sudden deviation crosses a threshold, the system identifies it as a potential accident.

\*\*Verification:\*\*

A short delay allows the user to cancel the alert using the push button if the detection was false.

\*\*Location Acquisition:\*\*

The GPS module retrieves the current coordinates of the vehicle.

\*\*Emergency Notification:\*\*

The GSM module sends an SMS with the location link to registered contacts.

\*\*Visual and Audio Alerts:\*\*

The LCD displays "Accident Detected!" and the buzzer sounds to indicate an active alert.

\## Circuit Overview

The image below shows the connection diagram for the project:

Key Connections:

\- GY-61 Accelerometer: Connected to A0, A1, A2 pins of Arduino Nano.

\- GPS Module (NEO-6M): TX → D3, RX → D4.

\- GSM Module (SIM800L): TX → D7, RX → D8.

\- LCD (I2C): SCL → A5, SDA → A4.

\- Buzzer: Connected to D9.

\- Push Button: Connected to D2.

\- Power: 5V and GND from Arduino Nano.

\## Features

\- Automatic accident detection using acceleration thresholds

\- Sends SMS alerts with real-time GPS coordinates

\- Manual override via push button to prevent false alarms

\- LCD display for live status updates

\- Low power consumption and compact design

\## Future Improvements

\- Integration with IoT platforms for real-time cloud monitoring

\- Mobile app for live vehicle tracking

\- Machine learning-based impact analysis for accuracy improvement

\- Voice call feature for emergency alerts

\## Developer

Arka Singha

B.Tech in Electronics and Computer Science

Kalinga Institute of Industrial Technology (KIIT), Bhubaneswar
