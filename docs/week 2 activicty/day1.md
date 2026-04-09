# DAY 1 OF INTENERSHIP

For full documentation visit [mkdocs.org](https://www.mkdocs.org).

#  DAY 1:
A smart temperature monitoring system uses a sensor and output devices to measure temperature and respond automatically.
![alt text](image.png)

Tools
DHT sensor → measures temperature
LCD → displays temperature values
LED → shows alert (high temperature)
Fan → cools the environment when temperature is high
Steps (How it works)
The DHT sensor reads the temperature continuously.
The microcontroller processes the data.
The LCD displays the current temperature.
If temperature is greater than a set value (e.g., 30°C):
LED turns ON (warning)
Fan turns ON (cooling)
If temperature is below the limit:
LED OFF
Fan OFF
Summary

The system monitors temperature, displays it on LCD, and automatically activates a fan and LED when the temperature becomes too high. 