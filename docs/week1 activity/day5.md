# DAY5 OF INTENERSHIP

For full documentation visit [mkdocs.org](https://www.mkdocs.org).

#  DAY 5: 
A smart temperature monitoring system uses sensors and output devices to measure and display temperature, and react when it exceeds a set value.

![alt text](image-1.png)

Components and Roles
DHT Sensor (e.g., DHT11/DHT22)
Measures temperature (and humidity) and sends the data to the microcontroller.
LCD (I2C or parallel)
Displays real-time temperature readings, e.g.
Temp: 28°C
LED
Acts as an alert indicator:
OFF → normal temperature
ON → temperature above threshold (e.g., >30°C)
How It Works (Step-by-Step)
The DHT sensor reads the temperature continuously.
The microcontroller (Arduino/ESP) processes the data.
The LCD displays the current temperature.
If temperature exceeds a set limit:
The LED turns ON (warning)
Otherwise, it stays OFF.
Simple Logic
IF temperature > 30°C:
    Turn LED ON
ELSE:
    Turn LED OFF

Display temperature on LCD