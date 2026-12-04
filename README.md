# H₂S Guard – AI-Based Wearable Exposure Monitoring

![SIH](https://img.shields.io/badge/Smart_India_Hackathon-2026-orange?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-Sixth_Sense-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype-green?style=for-the-badge)

## Project Overview

H₂S Guard is a wearable exposure monitoring prototype
designed to estimate Hydrogen Sulfide (H₂S) exposure
using passive colorimetric sensing, image processing
and AI-based quantitative analysis.

The proposed system aims to improve industrial worker
safety through digital exposure estimation, warning
alerts and personal exposure history monitoring.

## Hackathon Details

| Particular | Details |
|---|---|
| Event | Smart India Hackathon 2026 |
| Team Name | Sixth Sense |
| Problem Statement ID | SIH26118 |
| Theme | Smart Automation |
| Category | Hardware |
| Stage | Internal College Hackathon |

## Project Demonstration

[![Watch Project Demo](https://img.youtube.com/vi/1uKxfoS9exg/0.jpg)](https://www.youtube.com/watch?v=1uKxfoS9exg)

Click on the above image to watch the project demonstration.

## Hardware Prototype

<p align="center">
  <img src="./prototype.png" width="350" alt="H2S Guard Hardware Prototype">
</p>

The initial hardware prototype developed by Team Sixth
Sense demonstrates compact component arrangement,
hardware integration and enclosure design for the
proposed wearable monitoring system.

## Project Presentation

[View SIH 2026 Project Presentation (PDF)](./SIH2026-IDEA-Presentation-Format.pptx_20260930_105832_0000.pdf)

[Download Project Presentation](./SIH2026-IDEA-Presentation-Format.pptx_20260930_105832_0000.pdf?raw=true)

## Technologies and Concepts

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![AI](https://img.shields.io/badge/Artificial_Intelligence-blue?style=for-the-badge)
![ML](https://img.shields.io/badge/Machine_Learning-orange?style=for-the-badge)
![IoT](https://img.shields.io/badge/Internet_of_Things-green?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-purple?style=for-the-badge)
![Embedded Systems](https://img.shields.io/badge/Embedded_Systems-grey?style=for-the-badge)

## Problem Statement

Passive Colorimetric H₂S Exposure-Dosimeter Wristband
with AI-Based Quantitative Reading.

Conventional visual sensing patches require manual
interpretation. H₂S Guard proposes combining passive
chemical sensing and digital image analysis for
personal exposure monitoring.

## Proposed Hardware Components

- ESP32-S3 / ESP32-CAM
- Camera Module
- OLED Display
- H₂S-Sensitive Colorimetric Patch
- Controlled LED Illumination
- Temperature and Humidity Sensors
- Buzzer
- Vibration Motor
- Rechargeable Battery
- Charging Circuit

## Proposed Key Features

- Wearable H₂S exposure monitoring
- Replaceable colorimetric sensing patch
- Camera-based colour analysis
- AI/ML-based exposure estimation
- Temperature and humidity compensation
- OLED-based exposure indication
- Buzzer and vibration alerts
- Digital exposure history
- Web-based monitoring dashboard

## Proposed System Architecture

```mermaid
flowchart TD
    A[H2S Exposure] --> B[Colorimetric Sensing Patch]
    B --> C[Camera and LED Illumination]
    C --> D[ESP32 and Image Processing]
    D --> E[Colour Feature Extraction]
    E --> F[ML-Based Exposure Estimation]
    G[Temperature and Humidity Data] --> F
    F --> H[OLED Display]
    F --> I[Buzzer and Vibration Alerts]
    F --> J[Digital Exposure History]
    J --> K[Monitoring Dashboard]
```

## Working Principle

1. The passive sensing patch changes colour when
   exposed to hydrogen sulfide.

2. A camera captures the sensing patch under
   controlled LED illumination.

3. Image processing extracts colour features using
   RGB, HSV, CIELAB and Delta E.

4. A proposed machine learning regression model
   estimates H₂S exposure using calibrated data.

5. Temperature and humidity compensation is
   considered to improve measurement reliability.

6. The system is designed to display estimated
   exposure readings and generate warning alerts.

7. Digital exposure records can be maintained
   for further monitoring and analysis.

## Innovation and Uniqueness

- Integration of passive chemical sensing and AI
- Camera-based quantitative exposure estimation
- Compact and modular wearable design
- Replaceable colorimetric sensing patch
- Controlled optical measurements
- Environmental compensation
- Digital exposure history

## My Individual Contribution

- Idea development and brainstorming
- Electronic component selection
- Hardware design and planning
- Prototype development
- PPT designing and preparation
- Technical presentation
- Team collaboration and problem-solving

## Potential Applications

- Oil and gas industries
- Chemical manufacturing plants
- Wastewater treatment facilities
- Industrial worker safety monitoring
- Occupational exposure monitoring
- Environmental monitoring research

## Estimated Prototype Cost

INR 2,000 - 3,000 (proposed estimate).

## Skills Gained

- Internet of Things (IoT)
- Embedded Systems
- ESP32 Microcontrollers
- Hardware Prototyping
- Sensor Interfacing
- AI and Machine Learning Fundamentals
- System Architecture Design
- Technical Research
- Teamwork and Problem-Solving
- Technical Presentation

## Future Enhancements

- Laboratory calibration and validation
- Machine learning model training and optimization
- Cloud-based exposure data storage
- Real-time cloud monitoring dashboard
- Mobile application integration
- Automated SMS and email notifications
- Industrial testing and safety certification

## Research References

- Zhang et al. (2023), A Visual Color Response Test
  Paper for the Detection of Hydrogen Sulfide Gas
  in the Air, Molecules.

- Engel et al. (2019), Screen-printed colorimetric
  sensor for H₂S detection in ambient air.

  https://pubmed.ncbi.nlm.nih.gov/30857132/

## Project Status

Academic concept and initial hardware prototype
developed for the Smart India Hackathon 2026
internal college round.

The proposed AI/ML-based exposure estimation requires
further training, calibration and validation.

## Team

Team Sixth Sense

## Institution

Rajiv Gandhi Institute of Technology, Mumbai

## Department

Electronics and Telecommunication Engineering

## Disclaimer

This project is intended for academic and research
purposes. It is not a certified industrial gas
detector or a replacement for approved occupational
safety monitoring equipment.
