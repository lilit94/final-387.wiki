Welcome to the final-387 wiki!

**1. What is my project?**
My project is to build a auto moved toy car. When the toy senses an object in its path, it will avoid it by changing direction.

**2. What is my project for**

My project can be used in Robot exploration. For some reasons, such as distance, poor environment, human can not control the robot directly. So that robot have to avoid object by itself. My work is suit for this condition.

**3. How it design**

I use proximity sensor to determine whether or not there is a object in front of it. I found that using three proximity sensor is the best choice. At the beginning, I used 5 proximity sensors and put them around the toy car. However, they just effect each other and crushed all the time. Then I found that I have to make the distance between proximity as large as it can. Therefore, three proximity sensors on two different boards is the final design. I will use Arduino MKR1000 and it is connected through Wi-Fi with mobile device. The toys can be controlled from any computer or mobile device, through the web browser or the Universal Windows app. The Arduino is programmed to run a small web server. Therefore, the toy can just run by it self. I use a software called EVOthings workbench, and download the application called Evothings Viewer in iPhone. So, using this application I can build a mobile application that connects to my RPi 3 using Bluetooth Low Energy. By the way, the language it used is Java.

**4. Difficulty**

In deed , I have used many different sensors to let toy avoid object in front of it. Firstly, I used PIR motion sensors to detect any movement, within a 360º. There are also LED "status" lights positioned inside the base that will light up anytime one of the PIR sensors detects motion. Once motion is detected, the toy rotates the camera base to point in that direction. However, all motion sensor will reflect when the toy moving. Therefore, motion sensor can not use like that. Then I used distance sensors. However, distance sensor only measure the value of voltage, which can not be accurate, making the toy car sometimes works, sometime doesn’t. Finally, I found that proximity sensor is the best for my project, due to the boolean value it gave.