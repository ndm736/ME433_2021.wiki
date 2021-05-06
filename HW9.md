** Not ready yet**

[For reference, a display video from 2020, a single color OLED display](https://youtu.be/F6LFSSA6TWw)  

[Display video for 2021, a full color IPS display](https://youtu.be/uMY8naZ_bUg) 

In ME333 we interfaced to a simple 16x2 character display with the NU32, using something like [this LCD from Sparkfun.](https://www.sparkfun.com/products/255) This type of display typically uses parallel communication, requiring lots of pins. The PIC32MX170 is lacking in pins, so we'll use a display that uses SPI without CS (2 pins + 1 data control pin) and get a larger area to write to as well.  

An LCD is a two dimensional array of pixels used to display data. Each pixel has three little screens, tinting the light that passes through them red, green, and blue. A white backlight behind all of the pixels passes through the screens, creating the color you see. 

We will use a [240 x 240 pixel IPS LCD](https://www.aliexpress.com/item/32959344919.html?spm=a2g0s.9042311.0.0.50904c4dIFFWhE), 1.8 inches diagonal, communicating using an adjusted type of SPI.

The LCD has a built in controller, a ST7789. With the highest color depth resolution (2 bytes per color), it takes 240 x 240 x 2 = 115200 bytes of data to fill the screen! That's a lot of memory. We will not be able to "double buffer" our screen, so you have to tell the screen the color of a pixel as you calculate it.

The [ST7789 folder](https://github.com/ndm736/ME433_2021/tree/main/st7789) contains updated SPI files, and ST7789.c and ST7789.h with functions that:
* initialize SPI and the associated pins
* initialize the LCD 
* write a color to a single pixel at the location (x,y), where (0,0) is the top-left of the screen.
* set the color of the background (make all the pixels the same color)

The code uses SPI1:
* SDO1 is B13
* SCK1 is B14  

The LCD requires an additional pin to know if a byte is a command or represents data. This code uses:
* DC is B12

And a pin to reset the controller:
* B15 is RES

font.h contains a two-dimensional constant array called `static const char ASCII[96][5]`. Every row in ASCII contains 5 chars whose bits describe the image of a character (if you literally drew the bits of a byte in a column, with the bytes next to each other). For example, a space is 5 0x00's, or a blank 8x5 pixel image. A "!" is two blank columns, a column that draws a !, and two more blank columns. The variable ASCII describes a fixed-width font! The rows are in the order presented by the [ascii table](http://en.wikipedia.org/wiki/ASCII#ASCII_printable_code_chart), the same one used by sprintf() to convert chars into letters and numbers. ASCII will be used in the homework to draw text to the LCD.

**HW9**

* Create an algorithm to take an ascii character, like 'H' (also represented by decimal 72), and draw it so that the top left corner is at any pixel location, using `LCD_drawPixel` to write the ASCII matrix contents to the LCD. For example, the first byte in the image is 0x7f, or 0b01111111. So the pixel at (x,y) should be off, (x,y+1) should be on, (x,y+2) should be on, and so on. The second byte is 0x08, or 0b00001000, so the pixel at (x+1,y) should be off (and so on) and the pixel at (x+1,y+1) should be off. Do this for every byte in ASCII for the character your are displaying. Be sure to check if the pixel location exists before trying to write to it (if the start location is (158,125) you will run out of room in both the x and y directions). 
* When you have written a function that can draw one character to the LCD, make a char array with sprintf(), and call your function in a loop to display every character in the string.   
* Also write a function that can draw a progress bar, using a start position and a length.
* Make a new folder called HW9 in your git folder and add your code. Make a video of the LCD showing "Hello world %d!" starting at (28,32), and below it a progress bar with the length of the displayed integer. Increment the integer from 0 to 100 at 10Hz, or as fast as it will go, displaying the live FPS.  
* Just for reference, how many characters can be displayed on the screen at the same time? How long does it take to fill an entire row with characters? Show a live frames-per-second reading on your screen with the entire screen filled.  

Hints:  
* The character array `char message[10]; sprintf(message,"hello");` contains 6 characters ('h' 'e' 'l' 'l' 'o' '/0') where '/0' is decimal 0. So, if you loop through message, you know to stop when you get to a '/0': `int i = 0; while(message[i]){ display_character(array[i]); i++;}`  
* The characters in ASCII start at 0x20 in the ascii table, so if you know the character you want to display, its location in ASCII is its decimal value minus 0x20.  