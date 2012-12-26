# Introduction
Zeppelin is a web interface/control system for the [Parrot AR.Drone 2.0](http://ardrone2.parrot.com).

## AR.Drone 2.0 Hardware
![Drone](http://www.sussex-model-centre.co.uk/uploads/AR-Drone-2.0-b.jpg)

The AR.Drone 2.0 runs the Linux 2.8.32 kernel, and has a busybox shell which is accessible via telnet.
Anonymous FTP is also available.

### Controller
| Component                                   | Part/Spec                                              |
|:--------------------------------------------|:-------------------------------------------------------|
| CPU                                         | 1GHz 32bit ARM Cortex A8                               |
| Video Coprocessor                           | 800MHz DSP TMS320DMC64x                                |
| RAM                                         | 1GB DDR2 RAM @ 200MHz                                  |
| USB                                         | 2.0                                                    |
| Wireless                                    | (Atheros?) Wireless B/G/N Chipset                      |

### Sensors
* 3 axis gyroscope 2000&deg;