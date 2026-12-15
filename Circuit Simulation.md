# Abstract

This project involves building a cyberdeck using a Raspberry Pi 4. It combines a 7-inch touchscreen, a mini wireless keyboard, a rechargeable power bank, and a cooling fan inside a custom-made protective case.

For the circuit simulation, Wokwi was used, while Fusion 360 was used to create the 3D design.

## Circuit Simulation

For the circuit simulation, I used Wokwi.

**Link to Wokwi:** https://wokwi.com/
**Link to my simulation:** https://wokwi.com/projects/483358947206456321 

i)To get started, simply log in to Wokwi. When you first click on the link, the interface you will see looks like this:
![Wokwi Homepage](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/2.png)


ii)Then click on the sign in button on the top right:
![Wokwi log in](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/1.png)


iii)After logging in, click on "Pi Pico" and then scroll down and select micro python from the list of starter templates:
![Wokwi starter templates](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/3.png)


iv)When you select the micropython option, you will see something like this:
![Wokwi micropython](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/4.png)
v)For the simulation of the cyberdeck, these are the essential components:
1) LCD (represents the touch screen)
2) Temperature sensor
3) Red button(power button)
4) Blue button(music/reading button)
5) Yellow button(next button)
6) LED
7) Servo(this is a stand in for the cooling fan)
8) Buzzer(stand in for the speakers/headphones of the deck)
9) Pico ( stand in for the raspberry pi) 

vi)This is how the components look like when laid out:
![circuit](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/5.png)

### Building the Circuit Simulation
1
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/6.png)
I connected each button with two wires: one to its own signal pin on the Pico and the other to ground (GND).

**Red button**: I connected its upper-left pin to GP14 and its lower-left pin to a ground pin. It turns the cyberdeck on and off.

**Blue button**: I connected its upper-left pin to GP13 and its lower-left pin to ground. It switches between reading and music.

**Yellow button**: I connected its upper-left pin to GP12 and its lower-left pin to ground. It moves to the next page or tune.


2
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/7.png)
Then I connected the LED's anode, which is the bent leg, to GP15 on the Pico. Then I connected the other leg, the cathode, to a resistor, and connected the resistor to ground (GND). The resistor limits the current so the LED doesn't get damaged.


3
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/8.png)
After that I connected pin 2 of the buzzer to GP18 on the Pico, which sends the signal for the music, and pin 1 to ground (GND).


4
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/9.png)
Then I connected the servo's signal wire (PWM) to GP16 so the Pico can control its movement. I connected its power pin (V+) to VBUS, which supplies 5 V, and its ground pin (GND) to a ground pin on the Pico. In my simulation, the servo represents the cooling fan.


5
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/10.png)
I connected the temperature sensor's VCC pin to the Pico's 3V3 pin for power and its GND pin to ground. Then I connected the output pin (S) to GP26 so the Pico could read the temperature.


6
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/12.png)
After that I connected the LCD's VCC pin to the Pico's VBUS pin to give it 5 V power, and its GND pin to a ground pin on the Pico to complete the circuit.


7
![building CS](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20the%20circuit%20simulation/11.png)
Lastly I connected the LCD's SDA pin to GP0 and its SCL pin to GP1. SDA carries the data to the screen, while SCL sends the timing signal that keeps the Pico and LCD in step.
This is how the complete simulation looks.

## The Code
1. Importing the required tools

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/1.png)

I imported the tools for controlling the pins, adding delays and calculating temperature.


2. Talking with the LCD

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/2.png)

I set up communication with the LCD. nibble sends half a byte, send sends a full byte and line writes one row of text.


3. Starting the LCD

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/3.png)

These commands start the screen, set it up and clear it.


4. Setting up the parts

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/4.png)

I assigned a pin to each part. was remembers each button's last state, and the buzzer starts silent.


5.  Content and settings

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/5.png)

I stored three reading pages and two tunes. The variables keep track of what the deck is doing.


6. Reading the temperature

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/6.png)

This turns the sensor's reading into degrees Celsius.


7. Updating the screen

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/7.png)

status writes the bottom row. screen shows the off message, music or a reading page.


8. Detecting button presses

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/8.png)

This counts a press only once, even if I hold the button.


9. Controlling the fan

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/9.png)

The loop keeps checking the temperature. The fan switches on at 30 °C and off at 28 °C.


10. Button actions

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/10.png)

Red is power, blue changes the mode and yellow changes the page or tune.


11. Running the fan and music

![code 1](https://github.com/t-catzz-g/Cyberdeck/blob/main/Images/Images%20of%20circuit%20code/11.png)

When the deck is on, the servo swings if it's hot and the buzzer plays in music mode. The bottom row refreshes regularly.


## References
https://www.youtube.com/watch?v=WmmHiOXfQq8&list=PLPkO4DNYk4Z-Jr9Cgx1ra04A7T3qhteCL&index=2
https://www.youtube.com/watch?v=CZLzelDxyGI&list=PLPkO4DNYk4Z-Jr9Cgx1ra04A7T3qhteCL&index=3

I also used platforms such as google('s AI mode) to understand the function of ports of some circuit components and what some pins in the Pi Pico are used for.
