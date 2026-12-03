<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This parking lot has 3 spaces, and as they get used, the LEDs change from green to red, and when they become free again, they switch back to green. If at least one green LED is on, the blue LED will be on, which means that the parking barrier will allow passage. When all the LEDs turn red, the purple LED will indicate that the gate is closed and prevent cars from overfilling.

## How to test

The circuit processes the signals through logic gates and generates five outputs: three individual indicators to show the availability of the spaces and two general signals that determine whether access to the parking lot should remain enabled or blocked. In the physical implementation, the switches will be replaced by inductive and capacitive proximity sensors, which are responsible for detecting the presence of vehicles. Likewise, it is planned to replace the general indicators with a servo motor that operates an access barrier, allowing entry when spaces are available and blocking it when all three spaces are occupied. The circuit validation will be carried out by applying the eight possible combinations of the three digital inputs, checking that the outputs match the occupancy condition of each space. Afterwards, integration tests with the sensors and the access mechanism will be conducted.

## External hardware

It is planned that instead of using switches to activate the gates, capacitive and inductive sensors will be used to turn the gates on or off and provide a more accurate reading of occupied or unoccupied spaces (red LED or green LED). Finally, for the exits, it is planned to use servo motors or stepper motors to indicate when a space is available or not, in addition to sending an occupied signal to the responsible staff through warnings on the equipment being used and indicating from outside the parking lot through LED or LCD panels, small buzzers, or similarly, LED lights.
