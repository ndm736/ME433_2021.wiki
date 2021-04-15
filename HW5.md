We will use several types of digital communication protocols in this course. The first is UART - universal asynchronous receive and transmit, also called serial communication.  

[Here](https://youtu.be/WUkGI11IZyI) is a video that shows making a new project for the PIC, and adding the [Adafruit CP2104 Friend USB to UART converter](https://www.adafruit.com/product/3309) to communicate with your computer.  

The PIC that we are using does not have a USB peripheral, so we have no way of communicating with our computer directly. The Snap programmer has debugging capabilities, but no generic data transfer method. To get data back and forth, we will use a USB to UART converter chip from Adafruit (you may need to install drivers, see the Adafruit page). 

For this assignment, follow along with the video and program the PIC to send a message to your computer every time the pushbutton is pressed. The code is adapted from the NU32 UART functions, [here](https://github.com/ndm736/ME433_2021/tree/main/uart). Also, remove the 8MHz crystal and change you #pragma statements to use the internal FRC clock source so that we get 2 pins back (we'll need them for future projects).

**Save your code in a folder called HW5 on your repo, and make a short demonstration video, and submit both on Canvas.**