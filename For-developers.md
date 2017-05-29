Slimmer was only tested on Linux based operating systems. The main goal of the project is to run it on the piCore (Tiny Core) based piCorePlayer image.

The source code contains parts from the following libraries: _JsonCpp, libjson-rpc-cpp, libev, tclap_.

### Dependencies

* LCDProc's LCDd (runtime dependency)
* [lcdapi library](https://github.com/spdawson/lcdapi)
* ICU library
* curl library
* Optional: pikeyd

### Resource requirements

The size of the executable is under 300k if compiled with size optimization for _armv6_. CPU usage is under 1% on a RPi A+. The memory consumption is a bit high: it's ~40MB, but more than half of that space takes ICU's shared library, which is used to translate LMS provided strings to the configurable single-byte encoding (to match your LCD's encoding). It can be lowered significantly by building a minimal ICU library.

It works flawlessly on a piCorePlayer image on a RPi A+, and there is plenty of room and power to run anything else beside _squeezelite_, _slimmer_, _pikeyd_ and _LCDd_.

### Development environment

You can easily develop or test Slimmer on any kind of Linux operating system. On a desktop you can configure LCDProc's LCDd to use its **curses** driver. If you run LCDd in the foreground, you can see the emulated LCD output in the terminal window. Use 20x4 character display size, only that is supported at the moment.

You even do not need a player (ex. Squeezelite) installed on your development machine. You can control any of the Squeezeboxes found in your network by specifying its ID (MAC address) on the command line with the `--mac` option.

You can use your hw keyboard to control Slimmer. Just specify its device file on the command line with the `--input` option. Make sure, that the OS user running Slimmer has read permission on that device file.

Of course controlling with a normal keyboard is a bit frustrating. Slimmer was designed with a rotary encoder in mind, to behave like the Squeezebox Boom. So you have to hit KEY_LEFT and KEY_RIGHT many times to have the same effect as rotating the encoder. Key repeats are also handled for these two keys.

You can find a script and an LCDd.conf I'm using on my development machine here:
[https://github.com/terba/slimmer/tree/master/scripts](https://github.com/terba/slimmer/tree/master/scripts)

### Pikeyd

I modified Pikeyd found at [https://github.com/dozencrows/pikeyd/tree/rotary](https://github.com/dozencrows/pikeyd/tree/rotary). I made some code clean up and modified the timing of the main cycle reading GPIO. It eats a bit more CPU (~1.3% on a RPi A+) than the original code, but it does not misses fast rotary encoder events (when you rotate it fast). I will publish that code too later on.

I also made an **udev rule file** for _pikeyd_ to seamlessly integrate it into the OS.