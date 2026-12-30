# rp-extio: Turn your devboard into an embedded peripheral explorer for Linux

## Backstory

I have a hobby-ish (some of my boards are now in production as part of salaried work, so I'm not entirely sure that still counts as a hobby!) of doing small PCBs and electronics design. As part of that, it's not infrequent that I have to look at devices that use I2C, SPI, UART, GPIOs etc to connect to and interact with.

There are different approaches for doing this. One is to make a dev board and then write a firmware that allows you to interact with your stuff. Another is to take a small microcontroller, or a small computer such as a Raspberry Pi, and use that to interact with the components, like an Arduino or suchlike. There are also many dedicated products, such as the Bus Pirate (which is RP2350-based) and FPGA-based tools that allow you to interact more directly, and write little routines to talk to peripherals in a very flexible manner, almost as close as doing it with your microcontroller or your circuitry directly. But those often require specific toolchains, and each of these tools has its own way of doing things. Connecting them to your computer is not always the easiest thing, and I've found that iterating quickly is not trivial unless you're very used to the tool.

So I really wanted a way to do this more easily, as flexibly, and cheap.

I wanted to be able to do this with just what's in my house, and not have to order yet another board, yet another devkit, yet another adapter. I just wanted to grab something that I have on hand, plug it into my computer using USB, plop it into a breadboard, and get going.

This is where the idea for **rp-extio** came in.

You get an inexpensive dev kit, such as a Raspberry Pi Pico 2, or one of the numerous ESP32 dev kits. On my desk here, I currently have a Pico 2 and an ESP32-C3-DevKitM-1. These are just very common microcontroller dev kits that you can purchase for less than 5 dollars. I do projects with those as well, for one-offs that don't need their own PCBs.

The interesting thing is that they come with a USB port that can be used by the firmware and not just as a power input, and they're often pretty close to what you'd use to make your own devices. The Picos, for example, are built around the RP2040 and RP2350 microcontrollers, and I use those in many of my designs directly. There are many, many devices that are ESP32-based, so that's also common as a base to make actual devices. Now, if you're going fully custom and you're doing STM32 or whatever, then this won't really match, but it doesn't really have to. I'm sure that if you're in this hobby, you probably have a couple of Picos and/or a couple of ESP32s lying around, because they're just great hobby-grade devices that you can also integrate into your products fairly easily. And they're cheap.

But I still didn't want to plug in a Pico, have to upload code to it, and then interact with that by sending payloads or logs back and forth through the console or anything. I wanted something that was really plug and play, but also super flexible.

So what I developed is a little bit of very flexible firmware, written in Rust, and a small kernel module, written in C. (I did try writing the module in Rust too, but it ended up being more faff than it was worth.) Then there's a little userspace daemon and a userspace utility, including a TUI for a convenient interface.

The Pico 2 and an ESP32-C3-DevKitM-1 are the ones that work out of the box right now, because they're what I had on hand when I did the project. But there's nothing special about them, and it's fairly easy to add support for whatever other board you might have.

## How it works

First up, you have to clone the git repo and get the Rust toolchain set up and the software compiled. Maybe at some point I'll get it pre-built but I haven't gotten around to it, and typically I'll already have my toolchains set up anyway.

<https://github.com/passcod/rp-extio>

The way it works is that you plug your board into your computer, and you flash it with one command: `just flash pico2` or `just flash esp32c3`. If it's a brand new Pico 2, it will start in the right mode for that. If not, you have to hold the BOOTSEL button while plugging it in, the first time. The board then automatically reboots into the new firmware, and you can start the TUI, which offers you the interface for management.

Right at this point, it already has a default configuration, and it exposes the I2C and SPI ports, and whatever GPIOs remain available on your dev board, directly as Linux devices. There are many, many libraries for existing programming languages and ecosystems that can interact with Linux I2C and SPI devices, and any software like that will trivially work, because these are *real* Linux SPI, I2C, and GPIO devices.

Once everything is compiled and installed, from flashing the board to plugging your I2C or SPI device into your breadboard, you can be driving your peripheral directly from Linux in as little as five minutes.

The TUI also allows you to reconfigure the different peripherals. Most dev kits and microcontrollers have overlapping pins for the different I2C devices, the different SPI devices, and so on. If you need several I2C buses, and your board has them, you can turn them on in the TUI directly. You can remove I2C devices and put new SPI ones in, enable or disable GPIOs, and so on. This is all reconfigured at runtime: you don't need to reflash the device, and you get your new devices on Linux to play around with.

The Pico 2 also has an LED built into the board, and there's control for this: you can just set it on and off from the TUI, or with a little CLI program. On ESP32 dev kits, it's not infrequent to have a full RGB LED, and there's also support for setting its colour and intensity. Even without that, you can plug in external LEDs and drive them using PWM. This uses the PWM peripheral in the microcontroller directly, so you don't need to write code that does this, and it's controlled via the TUI.

You can also use the ADCs, and you can even set up buttons. You mark a particular GPIO as a button in the TUI, and whether it's pressed on high or on low. Then you can have a command that will only return once the button is pressed, or released, or on an edge, that kind of thing. This is done by polling rather than with interrupts, but that's plenty fast for a button.

So this really makes it a toolkit that is super easy to get started with, and that uses hardware you most likely already have. It has really accelerated the way that I can functionality-test I2C, SPI, and other such devices. It doesn't replace more EE parts of the toolkit like oscopes and such, but it's a great complement to the set.

I also make hardware that adds onto Raspberry Pis. With this system exposing the peripherals on my breadboard directly as Linux devices, I can write the actual software for that hardware. Then I can take the resulting software and put it directly on the production system, with the peripherals connected to the Raspberry Pi itself, and it will work.

This blog post is a bit rambly, sorry, but I hope it helps someone!
