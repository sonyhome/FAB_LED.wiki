# FAB_LED
# Fast Arduino Bitbanging LED library

The goals of FAB_LED are

... to provide a super easy to use library, to control all types of addressable LEDs, on both ARM and AVR Arduino platforms, and possibly other ARM based systems such as Raspberry Pi, and maybe others. It lets the user manipulate arrays of pixels, and declare very simply what LEDs are on which port, and send the pixels in one command.

... to create a very efficient library that uses very little memory. In a comparison, FAB_LED implements in less than 800B of flash what FastLED or Adafruit's libraries do using over 3kB. The library will try to use zero or very little inline assembly to maximize readability and portability, relying on GCC compiler optimizations and the use of proper C++ constructs that will help the compiler do its job of compiling efficient code. Furthermore the library does not rely on pixel buffers saving precious RAM, allowing you to drive more pixels.

![](https://github.com/sonyhome/FAB_LED/blob/master/Documentation/Readme/Demo/LEDStrip.jpg)

## Status

Apr 30, 2016

### Implemented
[x] AVR CPUs
[x] ws2812b ws28** apa-104 apa-106 and sk6812** LED protocols
  [x] 3 and 4 byte protocols RGB and RGBW,
  [x] all color orderings RGB, GRB, BGR.
[x] parallel update of LED strips on two ports for faster displays, either by splitting the array in 2 blocks or interleaving the pixels.

### Pending
[ ] 2D array support
  [ ] Logical to physical remapping support
  [ ] Sprite support
[ ] APA-102 / SPI LED protocol
  [ ] support for 4B with brightness control or 3B for default max brightness
[ ] ARM0
  [x] Port access somewhat solved
  [ ] delay loop not implemented
[ ] PWM and UART bitbanging
[ ] Interrupt handler & DMA based transfers
[ ] parallel update of LED strips on two ports for faster displays, either by splitting the array in 2 blocks or interleaving the pixels.
