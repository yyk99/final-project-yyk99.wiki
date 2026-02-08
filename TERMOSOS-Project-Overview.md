# Overview

The project is to develop a device driver for an external temperature sensor. The current working name is _termosos_

```mermaid
graph TD
    Daemon[UDP daemon]
    Host[Host System Raspberry Pi 3+]
    Driver1[eth0]
    Driver2[TERMOSOS Driver]
    Device1{{Network}}
    Device2[Sensor]
    
    Daemon --> Host
    Host --> Driver1
    Host --> Driver2
    Driver1 --> Device1
    Driver2 --> Device2
    
    style Host fill:#4a90e2,stroke:#333,stroke-width:2px,color:#fff
    style Driver1 fill:#50c878,stroke:#333,stroke-width:2px,color:#fff
    style Driver2 fill:#50c878,stroke:#333,stroke-width:2px,color:#fff
    style Device1 fill:#f4a460,stroke:#333,stroke-width:2px,color:#fff
    style Device2 fill:#f4a460,stroke:#333,stroke-width:2px,color:#fff
```

# Target Build System
*buildroot* will be used

# Hardware Platform

- Raspberry Pi 3 A+ / B / b+ board
- Temperature sensor (DHT11 like)
- USB to TTL Serial 3.3V Adapter Cable
- USB Ethernet adapter. It is optional, but simplifies the network setup in case of Raspberry Pi 3 A+ board.

# Open Source Projects Used

- 3rd party open source library will be used to handle GPIO (most likely _libbcm2835_)
- examples from Raspberry Pi IoT In C, 3rd Edition by Harry Fairhead

# Previously Discussed Content

The content covered in previous assignments (aesdchar device driver), LDD3 book will be used in the project.
The build infrastructure similar to the `base_external` will be deployed as well.

# New Content

The interaction with real (bare) hardware was not covered previously and this will be new content in the project.
UDP connection-less model will be used in contrast to TCP connections discussed in the previous courses.

# Shared Material

No previous/shared materials are planned to use [?]

# Source Code Organization

- *Buildroot* will be hosted at [TBD]
- the termosos source code will be hosted in the [repository](https://github.com/yyk99/final-project-yyk99)

## Team project members:

* yyk99 A product owner
* yyk99 A developer
* yyk99 A developer

## Video demo

The project DEMO video is available [here](https://github.com/yyk99/final-project-yyk99/wiki/Final-Project-Video) 
