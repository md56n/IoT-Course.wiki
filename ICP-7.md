# Introduction
We used Node RED to create a temperature converter, and Node Red and an Arduino to simulate a traffic light

# Objectives
Build a flow on Node RED to convert temperature from Celsius to Fahrenheit.
Build a flow on Node RED to control LED lights from an Arduino.

# Methods and Workflow
1. Write a function that converts Celsius temperature to Fahrenheit.
![](https://github.com/md56n/IoT/blob/master/ICP%207/Documentation/Converter%20Function.png)
2. Connect the temperature converter node to openweathermap for current temperatures.
![](https://github.com/md56n/IoT/blob/master/ICP%207/Documentation/Flow%20Diagram.png)
![](https://github.com/md56n/IoT/blob/master/ICP%207/Documentation/Output.png)
3. Write a function to switch LED lights from green to yellow to red.
![](https://github.com/md56n/IoT/blob/master/ICP%207/Documentation/Toggle%20Output%20on%20Input.png)
4. Use a switch and the function node to control the Arduino.
![](https://github.com/md56n/IoT/blob/master/ICP%207/Documentation/Flow%20Diagram.png)

# Circuit Diagrams
![](https://github.com/md56n/IoT/blob/master/ICP%207/Documentation/Circuit%20Diagram.png)

# Videos
Celsius to Fahrenheit
![](https://youtu.be/JE8ve_P4wfw)
Traffic Signals
![](https://youtu.be/CXVhB6wqZX0)

# Parameters
We had to code in a language we were not familiar with.

# Evaluation & Discussion
Most of our time was spent figuring out how to write the traffic light code and how to upload the code to the Node RED website.

# Conclusion
We were able to make a temperature converter and a flow to control LED lights.