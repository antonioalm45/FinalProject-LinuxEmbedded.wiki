Smart Environmental Monitoring System (SEMS)

# Overview
The Smart Environmental Monitoring System (SEMS) is a low‑power embedded Linux device built on Buildroot or Yocto that collects and displays real‑time environmental data:

* Temperature
* Humidity
* Air Quality (VOC / CO₂)
* Light levels
* Optional: Motion detection or sound levels

The system uses a hardware sensor board connected to an embedded Linux device (e.g., Raspberry Pi, BeagleBone, or ESP32‑Linux board) and exposes the data:

via a local touchscreen UI, or
via a web dashboard hosted on the device, or
via MQTT/REST for IoT integration.

This project demonstrates key embedded Linux concepts:

Kernel configuration
Device drivers / I2C / SPI communication
Root filesystem customization
Interaction with low-level hardware
User-space applications in C or Python
Buildroot/Yocto customization

# Target Build System
Buildroot

# Hardware Platform
Raspberry Pi 4

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
```text
sems-project/
├─ buildroot/                        # submódulo
├─ br2-external/
│  ├─ Config.in
│  ├─ external.desc
│  ├─ external.mk
│  ├─ README.md
│  ├─ configs/
│  │   └─ sems_rpi4_sysv_defconfig
│  ├─ board/sems/
│  │   ├─ overlays/
│  │   │   ├─ etc/motd
│  │   │   └─ etc/init.d/S99sems      # SysV init script
│  │   ├─ post-build.sh
│  │   └─ post-image.sh               # copia Image -> kernel8.img
│  └─ package/sems-sensor-daemon/
│      ├─ Config.in
│      ├─ sems-sensor-daemon.mk
│      └─ src/main.c                  # daemon en C
└─ README.md
```

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
<img width="1824" height="1284" alt="image" src="https://github.com/user-attachments/assets/93aa9674-d14c-43e0-bb4e-d8b4adc5237c" />

## Team project members:

Antonio Almenara López: Buildroot configuration

# Schedule Page
TBD: Include link to shared schedule wiki page below.