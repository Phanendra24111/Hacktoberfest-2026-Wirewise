# Wirewise — Hacktoberfest Hack Day 2026

**AI-assisted visual inspection and debugging of physical breadboard circuits**

![Event](https://img.shields.io/badge/Hacktoberfest-2026-FF8AE2?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Gemma](https://img.shields.io/badge/AI-Gemma%204-4285F4?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![NetworkX](https://img.shields.io/badge/Graph%20Analysis-NetworkX-333333?style=flat-square)

[Participation Certificate](https://drive.google.com/file/d/1LrKZwiXq52LQHyAerMb_bs2wMerHO4EQ/view?usp=sharing) · [Original Team Repository](https://github.com/Dynamitenite/hacktoberfest-hack-day-coimbatore-x-init-club-and-idea-club)

## Hackathon Overview

| Detail | Information |
| --- | --- |
| Event | Hacktoberfest Hack Day 2026 |
| Date | October 8, 2026 |
| Organizers | INIT Club and IDEA Club |
| Location | Coimbatore, Tamil Nadu, India |
| Team | Team Vitality |
| Project | Wirewise |
| Participant | Tanala Phanendra |
| Role | Multimodal AI and vision integration |

This repository documents my participation and individual technical contributions to **Wirewise**, a collaborative project developed by Team Vitality during Hacktoberfest Hack Day 2026. The complete application source code is available in the original team repository linked above.

## Problem Statement

Debugging physical breadboard circuits can be challenging for beginners. A misplaced wire, an incorrect breadboard row, or a missing connection can prevent a circuit from working, even when its schematic is understood correctly. Manually comparing a physical circuit against a reference design is often time-consuming and error-prone.

## Proposed Solution

Wirewise is a web-based educational inspection tool that compares a photograph of a low-voltage breadboard circuit against a verified target circuit. It combines multimodal AI, computer vision, human verification and deterministic graph analysis to identify potential wiring discrepancies and show where they occur.

Rather than allowing an AI model to decide electrical correctness on its own, Wirewise separates visual perception from circuit verification.

## My Contributions

My primary responsibility was developing the AI vision integration for Wirewise.

- **Gemma 4 vision integration:** Integrated the Gemma 4 model API to analyze breadboard photographs and propose observations about components and wires.
- **Prompt engineering:** Designed structured prompts for extracting component types, wire endpoints and other visible circuit information from images.
- **Vision-provider adapter:** Designed the server-side abstraction for vision providers, separating AI inference from the rest of the application.
- **Offline demo provider:** Implemented a demonstration provider that returns scripted observations for synthetic demo images without requiring a live AI API.
- **Human-in-the-loop workflow:** Contributed AI-generated candidate observations to the review pipeline, allowing users to verify or correct detections before graph-based comparison.

## System Architecture

```mermaid
flowchart TD
    A[User uploads breadboard image] --> B[React frontend]
    B --> C[FastAPI backend]
    C --> D[OpenCV calibration and perspective correction]
    D --> E[Gemma 4 vision provider]
    E --> F[Candidate components and wires]
    F --> G[Human verification]
    G --> H[Verified circuit graph]
    H --> I[NetworkX graph comparison and rule validation]
    J[Verified target circuit] --> I
    I --> K[Visual discrepancy report]
    K --> B
    L[Offline demo provider] -. Alternative provider .-> F
```

My work focused on the vision-provider layer, candidate extraction and offline demonstration support. The diagram depicts the overall team architecture.

## Key Features

- Breadboard image upload and interactive calibration.
- OpenCV-based perspective correction and spatial mapping.
- AI-assisted component and wire identification using Gemma 4.
- Manual verification and correction of AI observations.
- Deterministic circuit graph comparison using NetworkX.
- Visual reporting of potential wiring discrepancies.
- Offline demonstration support using synthetic fixtures.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Backend | Python, FastAPI, Pydantic |
| AI and vision | Gemma 4, Google Gemini API, Google GenAI SDK |
| Computer vision | OpenCV, NumPy, Pillow |
| Graph processing | NetworkX |
| Optional local inference | Ollama |
| Version control | Git, GitHub |

## Team Vitality

| Member | Contribution |
| --- | --- |
| Aakaash Pavangat | React frontend, interactive image annotation and findings interface |
| **Tanala Phanendra (me)** | Gemma 4 integration, structured vision prompts, provider adapter and offline demo provider |
| Mohammad Liyakat Ali | OpenCV image processing, perspective correction and breadboard coordinate mapping |
| Govind Shrundan Reddy | FastAPI backend, NetworkX graph comparison, data models and rule validation |

## Key Learnings

- Integrating multimodal AI models into a practical software application.
- Designing structured prompts for visual information extraction.
- Separating probabilistic AI predictions from deterministic validation logic.
- Designing modular provider interfaces and offline demonstrations.
- Collaborating across frontend, backend, AI and computer vision components during a hackathon.

## Project Outcome

Team Vitality implemented the core Wirewise inspection workflow during the hackathon, including image calibration, AI-assisted observation extraction, human review, graph comparison and visual findings. Wirewise remains an educational prototype: it was tested on synthetic fixtures, and accuracy on real breadboard photographs has not been validated. It is not a substitute for professional electrical safety procedures.

## Project Resources

| Resource | Link |
| --- | --- |
| Participation certificate | [View certificate](https://drive.google.com/file/d/1LrKZwiXq52LQHyAerMb_bs2wMerHO4EQ/view?usp=sharing) |
| Complete application source | [Original team repository](https://github.com/Dynamitenite/hacktoberfest-hack-day-coimbatore-x-init-club-and-idea-club) |
| Technical documentation and setup | [Original project README](https://github.com/Dynamitenite/hacktoberfest-hack-day-coimbatore-x-init-club-and-idea-club#readme) |

## Acknowledgements

Thank you to INIT Club, IDEA Club and my Team Vitality teammates for the opportunity to collaborate and build Wirewise at Hacktoberfest Hack Day 2026.

The original team project is licensed under Apache-2.0. This README is a personal portfolio record of my hackathon participation and contributions; it does not claim sole authorship of Wirewise.
