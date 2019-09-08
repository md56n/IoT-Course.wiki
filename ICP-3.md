# Introduction
We used an Arduino UNO to make a weather station using a temperature sensor module, barometer module, light sensor module, UV sensor module, and a dust sensor module. Our circuit then displayed the results on an IDE monitor.

# Objectives
Create a weather station to display information on LCD
Connect Wifi Module and to transmit the data to ThingSpeak

# Methods and Workflow
1. Connect each sensor and the LCD module to Arduino so the weather information can display on LCD
2. Connect Wifi Module and set up the WiFi name and password in the program
3. Set up ThingSpeak to view the weather information online
![](https://github.com/md56n/IoT/blob/master/1.png)
![](https://github.com/md56n/IoT/blob/master/2.png)
![](https://github.com/md56n/IoT/blob/master/3.png)
![](https://github.com/md56n/IoT/blob/master/4.png)
![](https://github.com/md56n/IoT/blob/master/5.png)
![](https://github.com/md56n/IoT/blob/master/6.png)
![](https://github.com/md56n/IoT/blob/master/7.png)
![](https://github.com/md56n/IoT/blob/master/8.png)
4. Monitor the data on our mobile device

# Circuit Diagrams
![](https://github.com/md56n/IoT/blob/master/temp.jpg)
![](https://github.com/md56n/IoT/blob/master/barometer.jpg)
![](https://github.com/md56n/IoT/blob/master/dust.jpg)

# Videos
[https://youtu.be/p8MGQr4Gpuw](https://youtu.be/p8MGQr4Gpuw)

[https://youtu.be/PeRGZZK9OIo](https://youtu.be/PeRGZZK9OIo)

[https://youtu.be/PLOW34NdzlM](https://youtu.be/PLOW34NdzlM)

[https://youtu.be/kvV9fEn91-A](https://youtu.be/kvV9fEn91-A)

[https://youtu.be/HEqRSqNjAmE](https://youtu.be/HEqRSqNjAmE)

[https://youtu.be/tMAYSYKXId4](https://youtu.be/tMAYSYKXId4)

# Parameters
The PPD42NS has a default of pin 8, and the UV senor of pin 0. We can change the pin in our program.

# Evaluation & Discussion
Initially we had errors in our program but we were just missing some libraries which we downloaded. We were using a faulty WiFi module but we replaced it.

# Conclusion
Most of our time was spent solving the program errors and fixing the WiFi, but we were able to view the results on our LCD and on ThingSpeak.
