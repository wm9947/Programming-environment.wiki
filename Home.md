This project is for the programming environment which uses Scratch X and robot.
The purpose of this project is to make a program by the Scratch X which is visual programming environment to control the hardware such as motors.

**#Scratch X extension**
The extension is made by JavaScript to add blocks for providing special function.
The code follows Web standard; it means that UDP/IP transmission is not allowed.
So, it uses a Web socket to transmit data.
The Data Transmitter manage transmission.

**#The Data Transmitter**
It is made by JavaScript because the source code of the Web socket transmission is much simpler than C++ source code.
It includes JavaScript for the Web socket, UDP/IP to manage data.
It connects with Scratch extension and devices which can be Camera module(Xtion), or other hardware to control.

**#UDP data receiver**
It is UDP/IP program which is made by C++.
When the Data Transmitter sends a message to devices, it receives data.
The source code should modify for the purpose of the device.

**#Demo program**
it contains two Demo program, Skeleton and balloon.
The skeleton shows the what function can be used by Scratch extension.
The balloon is the example of the fun program.



