# ECSE_Design_Project-KATE-Pokalypse 

A 2-player arcade game where players race physical lego models on a conveyor belt a track by moving their hands up and down in front of a webcam.
Python handles the computer vision and game state, then streams real-time speed data over USB Serial to an Arduino that drives two independent stepper motors.

Features
Hand Gesture Control: Tracks player hand movements using MediaPipe and converts up-and-down arm pumps into motor speeds.
Real-World Motor Output: Motor speeds update live based on how fast each player pumps their hand.
Full Screen Menus: Features a 3-stage menu flow (Welcome, Instructions, and Gameplay) that displays custom graphics.
Arcade Cabinet Buttons: Built-in support for physical Red and Green arcade buttons, including short-press menu navigation and a long-press hard reset that automatically rewinds the motors back to the start line.

System Architecture

<img width="962" height="298" alt="image" src="https://github.com/user-attachments/assets/21365288-3e87-4cc4-91dd-44ed75dd1d3e" />

Arduino Pinout

<img width="562" height="607" alt="image" src="https://github.com/user-attachments/assets/19ff607b-81eb-41c8-8662-7498efe769a4" />

Hardware Requirements
- 1x Arduino Uno
- 2x 12V Stepper Motors (NEMA 17)
- 2x 12V Bipolar Stepper Motor Drivers (TB6600)
- 1x 12V 5A DC Power Supply (powers motors and button LED lights)
- 2x 12V Illuminated Arcade Buttons (Red and Green)
- 1x USB Webcam

Software Requirements
Python Dependencies - Install the required packages using pip:

pip install opencv-python mediapipe pyserial numpy

Arduino Dependencies : Install the AccelStepper library in the Arduino IDE via Tools -> Manage Libraries.

Controls
Action	Physical Button	Keyboard Equivalent
- Next / Confirm / Start	Red Button	D Key
- Back	Green Button (Short Press)	A Key
- Hard Reset & Rewind Motors	Green Button (Hold 2.5s) or Reset Button	R Key
- Quit Application	None	Q Key



