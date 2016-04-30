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