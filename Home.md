The TURAG-FeldBus protocol is a serial single-master bus protocol designed to be simple yet feature-rich. It is particularly suitable for controlling sensors, IO boards or smaller actuators such as servos and servo motors running on 8 bit or 32 bit microcontrollers like AVR or STM32.

In addition to electrical specifications, it defines a basic protocol that ensures that compatible devices can operate together on a single bus. It's very similar to [https://en.wikipedia.org/wiki/Modbus#RTU-mod Modbus RTU]. Based on the basic protocol, application protocols can be defined so that a wide variety of device classes can be controlled via a common bus.

The focus of the protocol is on rather simple devices that can do with a simple, stateless protocol and whose communication needs are small to medium in size. The firmware of these devices can usually also be updated [[Basic protocol specification#External_programming_of_slaves_via_the_bus|via a bootloader]].

### Overview

| Attribute | Description |
| --- | --- |
| elektr. Grundlage | RS-485 |
| mode | Single-Master |
| number of devices | max. 127 (32767) Slaves, genau 1 Master |
| max. packet size | variabel  |            
| baud rate | variabel |
| byte order | [Little-Endian](https://en.wikipedia.org/wiki/Endianness Little-Endian) |

### Protocol layers
TURAG-Feldbus specifies a simplified OSI model consisting of three layers.

| Layer | Description |
| --- | --- |
| Application Layer | [[Basic protocol]], additional device protocols (see below) |
| Network and Link Layer | [[Framing and device addresses]] |
| Physical Layer | [[Electrical requirements]] |

### Device protocols

