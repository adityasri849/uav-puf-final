# Lightweight Secure Communication System for UAVs Using PUF-Seeded Chaotic Encryption

## Overview

This project presents a lightweight secure communication architecture for Unmanned Aerial Vehicles (UAVs), integrating **Physically Unclonable Function (PUF)-based authentication** with **chaotic encryption** to enable secure image transmission.

The system is designed to address the conflicting requirements of strong security and low computational overhead in resource-constrained UAV platforms. It uses ESP32-based embedded hardware and ESP-NOW wireless communication to demonstrate secure image transfer between a UAV and a base station.

## System Architecture

The system consists of two primary components:

- **UAV Unit:** An ESP32-CAM module mounted on the UAV captures images for transmission.
- **Base Station:** An ESP32-based unit handles the communication and cryptographic operations, including image decryption.

The communication framework incorporates PUF-based device authentication, key generation and agreement, and chaotic encryption to protect transmitted image data.

## Key Features

- PUF-based device authentication and key generation.
- Key agreement between ESP32 devices.
- Lightweight chaotic encryption architecture.
- Wireless communication using ESP-NOW.
- Image acquisition using ESP32-CAM.
- Embedded implementation using ESP32 hardware.
- Python-based reference implementation and testing.

## Hardware Used

- ESP32 development board
- ESP32-CAM module
- UAV platform
- Base-station hardware
- Camera module

## Software and Technologies

- Embedded C / Arduino IDE
- Python
- ESP-NOW
- Chaotic cryptography
- Physically Unclonable Functions (PUF)
- Image processing and analysis

## Project Workflow

1. **Device Enrollment:** Establishes the initial device association through a wired enrollment process.
2. **PUF-Based Authentication:** Uses an emulated PUF mechanism for device authentication and key generation.
3. **Key Agreement:** Establishes shared cryptographic key material between communicating devices.
4. **Image Acquisition:** The ESP32-CAM captures images from the UAV.
5. **Encryption and Transmission:** The image is encrypted at the base station and transmitted wirelessly.
6. **Decryption:** The receiving base-station ESP32 decrypts the received image data.

## Performance Evaluation

The encryption framework is evaluated using image-encryption metrics, including:

- Information entropy
- Number of Pixels Change Rate (NPCR)
- Unified Average Changing Intensity (UACI)
- Adjacent-pixel correlation

Formal cryptanalysis and comparison against the AES standard are part of the remaining evaluation work.

## Repository Structure

The repository contains the implementation files, embedded firmware, Python reference code, and supporting project resources.

*The exact directory structure can be added here based on the repository contents.*

## Future Work

- Complete formal cryptanalysis.
- Conduct comparative evaluation against AES-based encryption.
- Further optimize computational overhead and embedded execution time.
- Evaluate robustness and reliability under practical UAV communication conditions.

## Authors

Developed as an academic engineering project focused on lightweight cryptography, embedded systems, and secure UAV communication.

## Acknowledgements

This project was developed as part of an undergraduate engineering capstone project.
