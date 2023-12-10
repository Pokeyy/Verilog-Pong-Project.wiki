Setting up the VGA simulator from square one takes a lot of time (probably 30min to 1hr), but it is extremely useful and speeds up development time in certain areas. I found this most useful when trying to figure out the visuals of our code, but testing out stuff like the physics/collisions were not as useful since the simulator runs very slow and may act differently compared to on the FPGA.
### Pros:
* Once fully set up, you can compile and simulate your changes in about a minute. Compare this to waiting 5+ minutes to generate bitstream and needing a VGA cable and a VGA monitor.
### Cons:
* Can't simulate UART/USB inputs
* Simulation runs extremely slow compared to the real thing

***

# Introduction
VGASIM and Verilator, the Verilog-to-C++ compiler that VGASIM uses, are best used with a Linux OS (honestly just think Linux is pretty good to develop on and we need real world experience with it too). Fortunately, Windows 10/11 has a built-in Linux emulator called Windows Subsystem for Linux (WSL).

## 1) Enabling WSL
Windows is actually running a virtual machine of Linux, so there's a few things you need to do:
1. Enable virtualization in BIOS
You can quickly check if you have virtualization enabled by opening Task Manager, going to the Performance tab, and clicking on CPU stats:
