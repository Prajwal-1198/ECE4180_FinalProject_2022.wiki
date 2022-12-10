# Accident Detection System

Team Members: Prajwal Vishwanath (A) & Akanksha . (A)

ECE-4180: Embedded Systems Design

Georgia Institute of Technology

## Table of Contents

1. [Project Idea](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022/wiki#table-of-contents)

2. [Parts Used](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022/wiki#parts-used)

3. [Schematic And Connection Guide](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022/wiki#schematic-and-connection-guide)

4. [Source Code](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022/wiki#source-code)

5. [Project Demo](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022/wiki#project-demo)

5. [Future Direction](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022/wiki#future-direction)

## Project Idea

Safety while driving a motorcycle is one of the most important things to take care off. And while it is possible that there might be the unfortunate situation of an accident occuring, it is paramount that in such a time we are able to get the necessary help and support from the right sources so that we ensure that the damage and risk to a person's life is kept to a minimum. However, it may not always be possible to have this kind of access to resources and help. In order to mitigate this situation as much as possible, our project aims to develop a system which will be able to detect the occurence of an accident and send out the relavent information required to call for help.

A top level implementation of the system is as follows: The accelerometer unit provided in the lab kit will collect real time data from the driver’s helmet, taking the perpendicular axis as reference. Once the MBED confirms a sudden change in acceleration through this data, the piezoelectric sensors are used to check where there was any major pressure impact along with the drastic acceleration change. If both of these sensors provide show true data, the system confirms that it is indeed an accident that has occured. In the case of an accident, an alert is sent to the website of the nearest medical center. Further, through the speaker provided in the lab kit, a siren will be played informing the nearby passengers of an accident just in case the victim is not in the near vision periphery. The integrated LCD screen will also display the necessary information about the victim like his blood type, medication allergies and emergency contact information.

The Flow Diagram of Our Implementation is as Follows:

![image](https://user-images.githubusercontent.com/120085585/206810481-0dd198f3-d370-4324-8777-a6655ad68e73.png)

## Parts Used

* [MBed](https://www.sparkfun.com/products/9564)
* [Speaker](https://www.sparkfun.com/products/11089)
* [Class D Audio Amplifier](https://www.sparkfun.com/products/11044)
* [9DoF Sensor (Accelerometer)](http://www.nextwarehouse.com/item/?2680738_g10e)
* [Piezoelectric Sensor](https://www.amazon.com/gp/product/B07KS5NV4V/ref=ox_sc_act_title_3?smid=A1NOQTMMT39TJ0&psc=1)
* [GPS Module](https://www.adafruit.com/product/746)
* [WiFi Module](https://www.sparkfun.com/products/17146)

## Schematic And Connection Guide

### Schematic Diagram

![image](https://user-images.githubusercontent.com/120085585/206802811-4ba1c95c-012b-4867-a697-926a290f521c.png)

### System Working

An MBed LPC 1768 Controller is used to control all the components. An accelerometer detects the acceleration along the X, Y and Z Axes. The change in acceleration along the perpendicular axes is used to raise a flag to detect a crash. Multiple Piezoelectric Sensors are taped around the device, which detects changes in pressure due to a sudden impact. When a sudden spike in a Piezoelectric Sensor reading is detected the corresponding flag is raised. The system detects an accident when both the flags from the Accelerometer and the Piezoelectric Sensor are raised.

On detecting an accident, the LCD Display displays the necessary information about the victim like his blood type, medication allergies and emergency contact information. The same is also sent to the hospital website using a WiFi Module. A speaker continuously plays a siren tone to alert any nearby passengers to the accident who are not in the near vision periphery of the victim.

### Conntection Table

![image](https://user-images.githubusercontent.com/120085585/206803559-a039fde6-47f9-41d4-935b-6faa751a5760.png)

### Device Pictures

![image](https://user-images.githubusercontent.com/120085585/206810429-ee0ea429-c51b-4f25-8b94-28c017e958e1.png)

![image](https://user-images.githubusercontent.com/120085585/206810438-0bf09f23-d58c-4e19-a1b8-c4338a0d20a4.png)

## Source Code

[The Complete Source Code Can Be Found Here](https://github.com/Prajwal-1198/ECE4180_FinalProject_2022)

## Project Demo

[Click here to see the project demo](https://youtu.be/0h7U0F-rtEc)

## Future Direction

In such a safety critical system, reliability is paramount. It is possible some of the components may get damaged during the accident, and may not be able to carry out their respective functions. We plan to interface more components to the system to work as a backup in case the original components fail. Following are some of the plans:

* Interface a GSM Module to send a message alert to the user's Emergency Contact.
* Use of a Heartbeat Sensor to monitor the patients heart rate continuously.
* Develop an App for the system to connect it with multiple hospitals and make it a commercially viable solution.
* Interface an external antenna with GPS Module to acquire faster satelite fixes in closed areas.

Please stay tuned in as we continue working on the latest build!!

