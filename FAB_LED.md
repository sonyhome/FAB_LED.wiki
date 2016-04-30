# FAB_LED
# Fast Arduino Bitbanging LED library

The goal of FAB_LED is to provide a library to control all types of addressable LEDs, on both ARM and AVR Arduino platforms, and possibly other ARM based systems such as Raspberry Pi, and maybe others.

The library will try to use zero or very little inline assembly to maximize readability and portability, relying on GC compiler optimizations and the use of proper C++ constructs that will help the compiler do its job of compiling efficient code.

![](https://github.com/sonyhome/FAB_LED/blob/master/Documentation/Readme/Demo/LEDStrip.jpg)

## Status

Apr 30, 2016

### Implemented
* AVR CPUs
* ws2812b ws28** apa-104 apa-106 and sk6812** LED protocols
  * 3 and 4 byte protocols RGB and RGBW,
  * all color orderings RGB, GRB, BGR.
* parallel update of two LED strips for faster displays, either by splitting the array in 2 blocks or interleaving the pixels.

### Pending
* 2D array support
  * Logical to physical remapping support
  * Sprite support
* APA-102 / SPI LED protocol
  * support for 4B with brightness control or 3B for default max brightness
* ARM0
  * Port access somewhat solved
  * delay loop not implemented
* PWM and UART bitbanging
* Interrupt handler & DMA based transfers

# Design overview

* The library provides predefined pixel types to support all the native byte orders, rgb, grb, rgbw, etc.
* The library consists of one main class with template constants, which implements all the code.
* The constants define properties of the LEDs such as timings, byte order etc.
* The main API routine is sendPixels with heavy polymorphism, used to support all the different ways of representing pixels, from the different pixel types, to raw 24bit and 32bit types, to compact 16bit type (r5g6b5), to palette types (1bit, 2bit, 4bit and 8bit). Note that if you use a pixel type with a LED strip protocol that uses a different type, the display will be correct as the method will convert the pixel, but it will be slower. For example you can send an rgbw pixel to a WS2812B LED strip that expects a grb pixel, it will be converted. This is not the case with raw types.
* The main class is instantiated into the different LED protocol types.

Unlike many other LED libraries, the classes are not pixel classes. They do not store any data.
They are protocol classes, i.e. they define how you send the pixels to the LED strips.

To send pixels, a programmer:

* declares a LED protocol variable associated to a port via a template declaration  
`ws2812b<D,6> myLeds; // WS2812B LEDs on port D6`
* declares a pixel array using one of the predefined types (rgb, grb, rgbw, etc.) or a native type uint8_t, uint32_t, etc.  
`grb myPixels[32] = {}; // Declare an array of 32 pixels`  
or  
`uint8_t myPixels[32*3] = {} // Declare a raw array of 32 pixels`
* updates the pixels in the array to any desired pattern  
`myPixels[i].r = i; myPixels[i].r = 255-i; myPixels[i].b = 0;`
* writes the pixels out to the LED strip  
`myLeds.sendPixels(32, myPixels);`

That's it.

Now this paradigm is powerful than embedding the pixel buffer in the class:
* It allows you to define very compact arrays with compact types
* use palettes for effects
* send multiple arrays in a row to the same LED strip (you must disable/restore interrupts),
* define multiple protocols on the same port to push an array on a port where multiple LED strips with different protocols have been soldered together, 
* push the same array on multiple strips on different ports which can have the same or a different protocol, as pixels are converted to display correctly.




