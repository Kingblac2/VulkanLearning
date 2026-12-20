# Vulkan Learning

<h1 align="center">VULKAN LEARNING</h1>

<p align="center">
  Exploring low-level graphics programming and real-time rendering with Vulkan.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vulkan-1.2.170-AC162C?style=for-the-badge&logo=vulkan&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" />
</p>

---

<!-- HERO IMAGE -->
<p align="center">
  <img
    src="assets/vulkan-render.png"
    alt="Vulkan Learning - Real-time 3D Rendering"
    width="100%"
  />
</p>

<p align="center">
  <sub>
    REAL-TIME RENDERING · 3D MODEL RENDERING · SKYBOX
  </sub>
</p>

---

## Overview

**Vulkan Learning** is a C++ graphics programming project focused on exploring Vulkan, a modern, cross-platform, low-level graphics and compute API.

The project serves as a practical exploration of how modern graphics applications communicate with the GPU, manage rendering resources, and build real-time rendering pipelines.

The objective is to understand graphics programming beyond high-level abstractions by working directly with Vulkan's explicit API.

### Current Rendering Capabilities

- **3D Model Rendering** — Load and render 3D models in a Vulkan-powered rendering environment.
- **Skybox Rendering** — Render skyboxes to create an environment surrounding the 3D scene.

This project is actively evolving as I explore more advanced rendering techniques and graphics programming concepts.

---

## Demo

<p align="center">
  <video src="(https://github.com/user-attachments/assets/782c496b-d228-4591-ad80-949d602139f9)" width="100%" controls>
  </video>
</p>

<p align="center">
  <i>Vulkan renderer demonstrating 3D model and skybox rendering.</i>
</p>

---

## Technical Details

The project focuses on understanding the fundamental building blocks of a Vulkan rendering application.

### Graphics API

- Vulkan API 1.2.170
- Explicit GPU resource management
- Command buffer-based rendering
- GPU rendering pipeline

### Rendering Features

| Feature | Description | Status |
|---|---|---|
| 3D Model Rendering | Loading and rendering 3D models | Implemented |
| Skybox Rendering | Environment rendering using a skybox | Implemented |

### Project Resources

- `models/` — 3D model assets.
- `tex/` — Texture resources.
- `cubemap/` — Cubemap and skybox resources.
- `Includes/` — Header files and dependencies.
- `Libraries/` — External libraries.

---

## Project Structure

```text
VulkanLearning/
│
├── assets/                # README screenshots
│   └── vulkan-render.png
│
├── Includes/              # Header files and dependencies
│
├── Libraries/             # External libraries
│
├── Pehen/                 # Application source code
│
├── cubemap/               # Skybox / cubemap resources
│
├── models/                # 3D model assets
│
├── tex/                   # Texture resources
│
├── engine.h               # Engine header
│
├── Pehen.sln              # Visual Studio solution
│
└── README.md
```

---

## Requirements

| Requirement | Version |
|---|---|
| Vulkan SDK | **1.2.170 (Required)** |
| Graphics API | Vulkan |
| Programming Language | C++ |
| IDE | Visual Studio |
| Project Solution | Pehen.sln |
| Platform | Windows |

> **Important:** Vulkan SDK version 1.2.170 is required to build and run this application. Make sure the correct SDK is installed and configured before compiling.

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Kingblac2/VulkanLearning.git
```

### 2. Install Vulkan SDK

Download the required Vulkan SDK:

[Download Vulkan SDK](https://vulkan.lunarg.com/)

Install **Vulkan SDK 1.2.170** and ensure that the environment variables and development libraries are configured correctly.

### 3. Open the Project

Navigate to the cloned repository and open the Visual Studio solution:

```text
Pehen.sln
```

### 4. Build and Run

1. Open the solution in Visual Studio.
2. Verify the Vulkan SDK configuration.
3. Select the appropriate build configuration.
4. Build the solution.
5. Run the application.

---

## Tutorials & Learning Resources

This project was developed as part of my journey learning Vulkan, following the tutorial series by **Brendan Galea**.

His tutorials provided a foundation for understanding Vulkan's rendering concepts and implementation.

<p align="center">
  <a href="https://youtube.com/playlist?list=PLn3eTxaOtL2NH5nbPHMK7gE07SqhcAjmk">
    <img src="https://img.shields.io/badge/YouTube-Vulkan%20Tutorial%20Series-FF0000?style=for-the-badge&logo=youtube&logoColor=white" />
  </a>
</p>

**Credits:**

- Tutorial Creator: [Brendan Galea](https://www.youtube.com/@BrendanGalea)
- Resource: [Vulkan Tutorial Series](https://youtube.com/playlist?list=PLn3eTxaOtL2NH5nbPHMK7gE07SqhcAjmk)

All credit for the original tutorial content belongs to its respective creator. This repository is an independent learning project and is not affiliated with or endorsed by the tutorial creator.

---

## Motivation & Goals

The motivation behind this project is to develop a deeper understanding of graphics programming and the systems that power modern rendering engines.

Vulkan provides an opportunity to explore:

- Low-level GPU programming.
- Graphics pipeline architecture.
- GPU resource management.
- Rendering techniques.
- Explicit synchronization.
- Modern rendering engine design.
- Shaders

---

## Author

**Daksh Rajput**

Graphics Programming | Rendering Engineering | Game Engine Development

**Areas of Interest**

- Vulkan & Direct3D 12
- C++ and GPU Programming
- Rendering Engine Architecture
- Real-Time Rendering
- Game Engine Development

[GitHub Profile](https://github.com/Kingblac2)



