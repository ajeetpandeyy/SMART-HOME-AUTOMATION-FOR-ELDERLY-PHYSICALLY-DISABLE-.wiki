Welcome to the SMART-HOME-AUTOMATION-FOR-ELDERLY-PHYSICALLY-DISABLE- wiki!
Home automation for the elderly and Differently abled can provide increased quality of life for persons who might otherwise require caregivers or institutional care.
This project aims at achieving automation using the widely used mobile operating system ANDROID operating system. The electrical and home appliances can be controlled using the android mobile phones and Bluetooth Wireless Communication Protocol, which we can use to control electrical appliances with clicks or by voice commands. Commands are sent via Bluetooth to Arduino Uno. So you need not get up to switch on or switch off the device while watching a movie or doing some work.
even if you are out of your house and you forgot to switch off the appliances. many electrical and home appliances like light, fan, refrigerators, AC etc. can be controlled using the android operating system. this can also be implemented at workplaces.
The Android app on our smartphone sends data when we click on buttons or feed voice commands via Bluetooth in the mobile to Bluetooth module HC-05 connected with Arduino board. Received data pin TXD of the HC-05 is connected to Arduino. Arduino Uno processes the received data and controls the relay board accordingly.
 







Circuit and working of Home Automation
The home automation circuit is built around Arduino Uno board, Bluetooth module HC-05 and a 3-channel relay board. The number of channels depends on the number of appliances you wish to control. Arduino Uno is powered with a 12V DC adaptor/power source. The relay module and Bluetooth module can be, in turn, powered using a board power supply of Arduino Uno.
Bluetooth module. Bluetooth module used in this project is HC-05, which supports master and slave mode serial communication (9600-115200 bps) SPP and UART interface. Using these features, it can communicate with other Bluetooth-enabled devices like mobile phones, tablets and laptops. The module runs on 3.3V to 5V power supply.
Relay module. A relay allows you to turn on or turn off a circuit using voltage and/or current much higher than what Arduino could handle. Relay provides complete isolation between the low-voltage circuit on Arduino side and the high-voltage side controlling the load. It gets activated using 5V from Arduino, which, in turn, controls electrical appliances like fans, lights and air-conditioners, TV etc.
Components
ATmega8 micro-controller / 8051
Bluetooth module HC-05 – 1.
Bluetooth controller app Android app
5V Relays – 8
Lamp
DC Motor
Holder
5v Regulated Power Supply 1nos.
