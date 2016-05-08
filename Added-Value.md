Demo

https://www.youtube.com/watch?v=MW3s6tJ93Vo


**1. How it design**

The wiring for this project is simple and straightforward, however, due to the fact that there are 3 of everything the number of wires starts to add up quite a bit. 

the proximity sensors...

I used the model proximity sensors for this project. Each proximity sensor needs to be connected to a digital input (2-6) on the Arduino, 5V power, and ground. Actually, I can pop off the cover and the pins are marked underneath. I'll connect each proximity sensor to the corresponding pin later.

Raspberry Pi Setup

The application that we are going to run on the Raspberry Pi 3 is a application that makes use of the library Bleno. This library requires that you have installed the Bluetooth stack, Bluez. Lucky for you Bluez is pre-installed in the latest releases of Raspbian. 
In order to run the project, I need to install the Evothings Workbench ( 2.1.0-alpha2 or newer) on computer and the Evothings Viewer (iOS, Android) on smartphone. There is more detailed instructions available on Evothings homepage. 
Open the Evothings Workbench on my computer and press the Connect tab. In this tab, i will connect my smartphone with my computer in order to enable live updates of your mobile application project. Press the GET KEY button to receive a key.

Open the Evothings Viewer on smartphone and enter the key in the Connect Key field and press the Connect button. Now i have connected my workbench to my mobile phone.
Open the app tab in Evothings Viewer and locate the object named Raspberry Pi . Press the Copy-button and press the Create-button without making any changes in the pop up. Press the Code-button to access the application and to make the necessary changes described below.By the way, the language it used is Java.

**Overall**

I use proximity sensor to determine whether or not there is a object in front of it. I found that using three proximity sensor is the best choice. At the beginning, I used 5 proximity sensors and put them around the toy car. However, they just effect each other and crushed all the time. Then I found that I have to make the distance between proximity as large as it can. Therefore, three proximity sensors on two different boards is the final design. I will use Arduino MKR1000 and it is connected through Wi-Fi with mobile device. The toys can be controlled from any computer or mobile device, through the web browser or the Universal Windows app. The Arduino is programmed to run a small web server. Therefore, the toy can just run by it self. I use a software called EVOthings workbench, and download the application called Evothings Viewer in iPhone. So, using this application I can build a mobile application that connects to my RPi 3 using Bluetooth Low Energy. 


**2. Difficulty**

In deed , I have used many different sensors to let toy avoid object in front of it. Firstly, I used PIR motion sensors to detect any movement, within a 360º. There are also LED "status" lights positioned inside the base that will light up anytime one of the PIR sensors detects motion. Once motion is detected, the toy rotates the camera base to point in that direction. However, all motion sensor will reflect when the toy moving. Therefore, motion sensor can not use like that. Then I used distance sensors. However, distance sensor only measure the value of voltage, which can not be accurate, making the toy car sometimes works, sometime doesn’t. Finally, I found that proximity sensor is the best for my project, due to the boolean value it gave.