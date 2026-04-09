# DAY3 OF INTENERSHIP

For full documentation visit [mkdocs.org](https://www.mkdocs.org).

#  DAY 3 : 
STEP OF MAKING LED TURN ON USING ARDUINO IDE 
![alt text](image-2.png)
To turn on an LED in an IoT environment, you aren't just flipping a physical switch; you are sending a digital command through a network to a specific "address" (your microcontroller).Here is the clear, professional breakdown of the process from the cloud to the hardware.1. The Architecture: How the Signal TravelsThe "turn on" command follows a four-step path:User Interface (The Input): You press a virtual button on a dashboard (phone/web).Cloud Broker (The Messenger): The dashboard sends a message (usually via MQTT or HTTP) to a cloud server.Network Layer (The Bridge): Your Wi-Fi router receives the message and passes it to the microcontroller's IP address.Hardware Layer (The Action): The microcontroller receives the data and changes the voltage on a specific pin from $0V$ (LOW) to $3.3V$ or $5V$ (HIGH).2. The Physical Setup (The Hardware)You must create a complete circuit so the current can flow.The LED: Has a long leg (Anode/Positive) and a short leg (Cathode/Negative).The Resistor: Essential to prevent the LED from burning out. Usually a 220Ω or 330Ω resistor is used.Connection: * Connect the short leg to GND (Ground).Connect the long leg to a Resistor, then to a Digital Pin (e.g., GPIO 2 on an ESP32).3. The Logic (The Code)The "brain" of your IoT device needs two main pieces of logic:A. Defining the PinIn your setup, you must tell the board that the pin is an OUTPUT, meaning it will "push" electricity out rather than "pulling" data in.C++pinMode(2, OUTPUT); // Tells the board Pin 2 is for the LED
B. The "Listener" LoopThe board constantly "listens" for a message from the internet. When it receives a specific string (like "ON"), it triggers the physical pin.C++if (message == "ON") {
  digitalWrite(2, HIGH); // Turns the LED on
} else if (message == "OFF") {
  digitalWrite(2, LOW);  // Turns the LED off
}
4. The Cloud ConfigurationTo make this "IoT," you use a platform like Blynk, Adafruit IO, or ThingsBoard.Create a Digital Feed: Name it led_switch.Link the Widget: Add a "Switch" widget on your mobile app and link it to that feed.Authentication: Copy the API Token from the cloud into your code so the hardware knows which "switch" it should be listening to.
 