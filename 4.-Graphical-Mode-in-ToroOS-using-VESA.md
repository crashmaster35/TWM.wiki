# Introduction

This document details the design of the graphical subsystem for ToroOS using the VESA standard. The goal is to implement a graphical system that enables the creation and management of windows, 2D graphics, and user interaction via keyboard and mouse events.

# Objectives

* Configure and enable the VESA graphical mode in ToroOS.
* Implement a basic graphical API in Pascal.
* Provide the foundation for a graphical server and a window manager.

# VESA Graphical Mode

## Description
VESA allows for working with high resolutions and greater color depth, making it suitable for both modern hardware and virtual environments.

## VESA Mode Features

* Common resolutions: 1024x768, 1280x1024, etc.
* Color depth: Up to 32 bits.
* Video memory: Video memory mapping via VESA BIOS Extension (VBE).

# VESA Graphical Mode Configuration

## Initialization

The graphical mode is initialized via interrupt 0x10. The steps include:

* Searching for supported VESA modes.
* Choosing a compatible resolution.
* Setting the mode through an interrupt 0x10 call.
* Mapping the video buffer.

## Basic Graphical Functions

Implement:

* Draw pixels: Write colors at (x, y) coordinates.
* Draw basic shapes: Rectangles, lines.
* Manipulation of the video buffer.

# Development Plan

## Phases

* **Research:** Review documentation on VESA and VBE.
* **Design:** Define the graphical API and data structures.
* **Implementation:** Initialize the graphical mode and create basic drawing functions.
* **Testing:** Validate performance and stability.

## Required Resources

* **Development environment:** Lazarus IDE, Visual Studio Code, or others.
* **Compiler:** FreePascal.

# Future Considerations

* Support for double buffering.
* Graphic acceleration with VirtIO-GPU in the future.
* Adaptability to different resolutions.