# H₂S Guard – AI-Based Wearable Exposure Monitoring

## Smart India Hackathon 2026

| Project Details | Information |
|---|---|
| Team Name | Sixth Sense |
| Problem Statement ID | SIH26118 |
| Theme | Smart Automation |
| Category | Hardware |
| Stage | Internal College Hackathon |

## Project Overview

H₂S Guard is a wearable exposure monitoring prototype
designed to estimate Hydrogen Sulfide (H₂S) exposure
using a passive colorimetric sensing patch, controlled
optical imaging and AI-based quantitative analysis.

The proposed system aims to improve industrial worker
safety through digital exposure estimation, local
warning alerts and exposure history monitoring.

## Project Demonstration

[![Watch Project Demo](https://img.youtube.com/vi/1uKxfoS9exg/0.jpg)](https://youtu.be/1uKxfoS9exg)

Click on the above image to watch the demonstration.

## Technologies and Concepts

[ESP32]
[AI]
[ML]
[IoT]
[Computer Vision]
[Embedded Systems]

## Problem Statement

Passive Colorimetric H₂S Exposure-Dosimeter Wristband
with AI-Based Quantitative Reading.

Conventional visual sensing patches require manual
interpretation. Our proposed solution combines passive
chemical sensing with digital image analysis to improve
personal exposure awareness and monitoring.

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

## System Architecture

    H₂S Exposure
         |
         v
    Colorimetric Sensing Patch
         |
         v
    Camera and Controlled Illumination
         |
         v
    Image Processing
         |
         v
    Colour Feature Extraction
         |
         v
    ML-Based Exposure Estimation
         |
         v
    Display + Alerts + Exposure Logging

## Working Principle

1. The passive sensing patch changes colour when
   exposed to hydrogen sulfide.

2. A camera captures the patch under controlled
   LED illumination.

3. Image processing extracts colour features using
   RGB, HSV, CIELAB and Delta E.

4. A proposed machine learning regression model
   estimates H₂S exposure from calibrated features.

5. Temperature and humidity compensation is
   considered to improve measurement reliability.

6. The estimated exposure is displayed on the OLED.

7. The system is designed to generate alerts and
   maintain digital exposure records.

## Innovation and Uniqueness

- Combination of passive chemical sensing and
  digital optical interpretation.
- AI-based quantitative exposure estimation.
- Compact and modular wearable architecture.
- Replaceable sensing patch.
- Reference-based optical measurements.
- Personal exposure history and monitoring.

## My Individual Contribution

- Idea development and brainstorming.
- Selection of suitable electronic components.
- Hardware design and planning.
- Prototype development.
- Presentation design and preparation.
- Team collaboration and project presentation.

## Potential Applications

- Oil and gas industries
- Chemical manufacturing plants
- Wastewater treatment facilities
- Industrial worker safety monitoring
- Occupational exposure monitoring
- Environmental monitoring research

## Estimated Prototype Cost

INR 2,000 - 3,000 (proposed estimate).

## Future Enhancements

- Laboratory calibration and validation.
- Improved machine learning model accuracy.
- Cloud-based exposure data storage.
- Real-time remote monitoring dashboard.
- Mobile application integration.
- Automated safety notifications.
- Industrial testing and safety certification.

## Skills Gained

- Embedded Systems
- Internet of Things (IoT)
- Hardware Prototyping
- Sensor Interfacing
- AI and ML Fundamentals
- System Architecture Design
- Research and Problem Solving
- Teamwork and Technical Presentation

## Project Presentation

[View SIH 2026 Presentation](./SIH2026-Presentation.pdf)

## Research References

- Zhang et al. (2023), A Visual Color Response Test
  Paper for the Detection of Hydrogen Sulfide Gas
  in the Air, Molecules.

- Engel et al. (2019), Screen-printed colorimetric
  sensor for H₂S detection in ambient air.

  https://pubmed.ncbi.nlm.nih.gov/30857132/

## Project Status

Academic concept and hardware prototype developed
for the Smart India Hackathon 2026 internal college
round.

The proposed AI-based exposure estimation requires
further calibration, training and validation.

## Team

Team Sixth Sense

## Institution

Rajiv Gandhi Institute of Technology, Mumbai

## Department

Electronics and Telecommunication Engineering

## Disclaimer

This project is an academic research prototype.
It is not a certified industrial gas detector or
a replacement for approved occupational safety
monitoring equipment.
