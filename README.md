# Nathan Houlamy

<a href="https://linkedin.com/in/nathan-houlamy"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>

## My Projects

### QGroundControl Attack Chain

- **Description**: Multi-stage attack chain from one compromised PX4 drone to QGroundControl and the rest of the fleet. Graduate course on security of advanced networking and IoT.
- **Key Features**: Zero-click GCS crash through MAVLink video URI injection and CVE-2025-3887. Unauthenticated PX4 flight commands. Telemetry spoofing that holds a fake hover on the operator map.
- **Tech Stack**: MAVLink v2, QGroundControl v5.0.8, PX4 v1.15 SITL, GStreamer, GDB.
- **Focus**: Isolated lab. Public writeup without exploit payloads.
- **Repository**: [GitHub](https://github.com/nathanhoulamy/qgroundcontrol-attack-chain)

### Bluetooth Classic Key-Size Negotiation

- **Description**: Raspberry Pi 5 testbed that offers reduced Bluetooth Classic encryption key sizes on reconnect and records whether an authorized peer accepts them. University of Padova course project, with Mattia Favretto.
- **Key Features**: Patches the onboard BCM4345C0. EarFun Air Pro 4+ (2025) rejected 15-byte and 7-byte keys. Beats Solo3 (2016) accepted both and rejected 1 byte.
- **Tech Stack**: Raspberry Pi 5, Cypress BCM4345C0, BlueZ 5.82, HCI/LMP 5.0.
- **Focus**: KNOB-style measurement on devices we owned. No traffic decryption.
- **Repository**: [GitHub](https://github.com/nathanhoulamy/bluetooth-keysize-negotiation)

### PrivacyAlternative.com

- **Description**: A website that helps users find privacy-focused alternatives to popular software and apps.
- **Key Features**: Provides detailed explanations and comparisons for each alternative, enhancing user understanding and decision-making.
- **Tech Stack**: Built using Next.js and a Postgres database for a responsive and user-friendly interface.
- **Focus**: Promotes digital privacy awareness and empowers users to make informed choices.
- **Website**: [PrivacyAlternative.com](https://privacyalternative.com)

<img src="/privacy-alternative.jpg" alt="Description" width="300" height="auto">

### WallRice.xyz

- **Description**: A web utility that allows users to colorize their wallpapers using custom or built-in color palettes.
- **Key Features**: Offers extensive colorization settings, supports a variety of pre-built themes, and provides a real-time preview
- **Tech Stack**: Built with Next.js and the browser's Canvas API for local image processing with Lab color space calculations.
- **Focus**: Empowers users to personalize their wallpapers without relying on cloud processing.
- **Website**: [WallRice.xyz](https://wallrice.xyz) - [Github](https://github.com/groovykiwi/wallrice)

<img src="/wallrice.jpg" alt="Description" width="300" height="auto">

### cm-rgb-gui

- **Description**: GUI interfaces that serve the purpose of simplifying the usage of cm-rgb by gfduszynski.
- **Key Features**: Written in Python using PyGObject to ensure compatibility
- **Repository**: [Github](https://github.com/groovykiwi/cm-rgb-gui)

### passwd-utils

- **Description**: CLI Python script that checks if a password has been breached against the "Have I Been Pwned" API.
- **Repository**: [Github](https://github.com/groovykiwi/passwd-utils)

### Certifications

- **Google Cybersecurity Certificate (2025)**

[![TryHackMe](https://tryhackme-badges.s3.amazonaws.com/nathvnh.png)](https://tryhackme.com/p/nathvnh)
