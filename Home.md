# Overview: Smart Camera for Intelligent Desk Lighting
 
## 1. Project Objective
Develop a smart camera system using an Orange Pi board and Buildroot Linux that can recognize the owner sitting at the desk and automatically control the desk lamp based on hand gestures (number of fingers shown).
 
## 2. Key Features
 
| Feature                   | Description                                                                                   |
|---------------------------|----------------------------------------------------------------------------------------------|
| **User Recognition**      | Camera monitors the desk area. When the owner sits down, the lamp is automatically turned on.|
| **Gesture-based Control** | User adjusts lamp brightness by showing 1–4 fingers; each number corresponds to a brightness level. Showing 5 fingers turns the lamp off.|
| **Enhanced Experience**   | Lighting is adjusted without physical contact, supporting a modern and convenient workspace.  |
 
## 3. Technologies Used
 
| Component    | Details                                                                                   |
|--------------|-------------------------------------------------------------------------------------------|
| **Hardware** | Orange Pi board (suitable model for image processing), USB webcam or camera module, desk lamp with multi-level brightness (controlled via GPIO or relay/dimmer). |
| **Software** | Buildroot Linux (customized for embedded applications), OpenCV or Mediapipe for face and hand detection, custom control software. |
 
## 4. Operation Workflow
 
1. The system continuously processes images from the camera.
2. When the owner is detected at the desk, the desk lamp automatically turns on at a default brightness level.
3. The user can adjust the lamp’s brightness by showing 1–4 fingers, each gesture sets a corresponding brightness level.
4. Showing 5 fingers will turn off the desk lamp.
 
## 5. Benefits
 
- Provides convenience and a modern working experience.
- Reduces physical contact with devices, suitable for environments requiring hygiene or infection control.
- Creates a smart, energy-efficient workspace.
 
## 6. Team project members
- Tran Quang Khai (khaiquangtran)
 
## 7. Schedule Page
[Schedule Page](https://github.com/users/khaiquangtran/projects/2)