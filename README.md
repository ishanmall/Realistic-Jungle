# 🌴 Realistic Jungle – Interactive 3D Jungle Simulator

An immersive, interactive 3D jungle environment built with **Three.js and WebGL**, featuring procedurally generated vegetation, realistic environmental lighting, animated foliage, dynamic wind, rain, and first-person exploration.

🌐 **Live Demo:** https://realistic-jungle.web.app/

📂 **GitHub Repository:** https://github.com/ishanmall/Realistic-Jungle

## 🌿 Overview

Realistic Jungle is a browser-based 3D environment designed to recreate the atmosphere of a dense natural jungle. It features a procedurally constructed landscape filled with different types of trees, vegetation, plants, and ground surfaces.

The environment combines real-time 3D rendering with custom shader effects and mathematical animation techniques to simulate natural movement and changing environmental conditions.

Users can freely explore the jungle, adjust environmental settings, and experience different atmospheric conditions directly in their browser.

## ✨ Features

### 🌳 Procedural 3D Vegetation
- Multiple varieties of trees and tropical vegetation.
- Procedurally generated branches, trunks, leaves, and foliage.
- Large-scale vegetation distribution across the landscape.
- Different vegetation sizes and shapes for environmental variety.
- Custom-generated textures for bark, leaves, and forest surfaces.

### 🍃 Dynamic Wind Simulation
- Animated tree branches and foliage.
- Mathematical wind-gust simulation.
- Adjustable wind intensity.
- Natural-looking movement using custom vertex shader modifications.
- Individual phase variations for different vegetation instances.

### 🌦️ Environmental Simulation
- Adjustable time-of-day system.
- Dynamic sunlight and directional lighting.
- Atmospheric fog and environmental color changes.
- Interactive rain effect.
- Changing lighting conditions based on the selected time.

### 🚶 First-Person Jungle Exploration
- Interactive 3D camera.
- Free-look camera movement using mouse dragging.
- WASD keyboard movement.
- Walk button for movement.
- Running using the Shift key.
- Camera movement constrained within the environment.

### 🎨 Real-Time Rendering
- Three.js-based 3D rendering.
- WebGL graphics.
- Custom shader modifications.
- Instanced rendering for large vegetation populations.
- Dynamic shadows and atmospheric lighting.
- Real-time animation loop.

## 🎮 Controls

| Control | Action |
|---|---|
| Mouse Drag | Look around |
| W | Move forward |
| A | Move left |
| S | Move backward |
| D | Move right |
| Shift | Run |
| Walk Button | Hold to move forward |
| Time Slider | Adjust time of day |
| Wind Slider | Adjust wind intensity |
| Rain Toggle | Enable or disable rain |

## 🧮 Technical Concepts

The project incorporates mathematical techniques to simulate natural environmental behaviour.

**Tree Trunk Bending**

Uses a height-dependent bending function to create natural branch and trunk movement.

**Wind Gust Simulation**

Combines multiple sine waves with individual phase offsets to produce varying wind motion.

**Golden Angle Distribution**

Uses the golden angle (approximately 137.5°) for natural leaf positioning.

**Atmospheric Fog**

Uses exponential distance-based fog calculations to create depth and atmospheric perspective.

**Leaf Backlighting**

Implements a custom lighting contribution to simulate light passing through illuminated foliage.

## 🛠️ Technologies Used

- **JavaScript** – Core application logic.
- **Three.js** – 3D graphics and scene management.
- **WebGL** – Hardware-accelerated rendering.
- **GLSL Shaders** – Custom vegetation animation and lighting effects.
- **HTML5** – Application structure.
- **CSS3** – Interface styling.
- **Firebase Hosting** – Web deployment and hosting.

## 🚀 Run Locally

Clone the repository:

```bash
git clone https://github.com/ishanmall/Realistic-Jungle.git
```

Navigate to the project directory:

```bash
cd Realistic-Jungle
```

Open `public/index.html` using a local development server.

You can also use VS Code Live Server to launch the project in your browser.

No separate build process is required for the current single-file implementation.

## 📁 Project Structure

```text
Realistic-Jungle/
│
├── public/
│   └── index.html
│
├── .agents/
│   └── skills/
│
├── .firebaserc
├── firebase.json
├── .gitignore
└── skills-lock.json
```

## 🎯 Project Objective

The objective is to develop an interactive 3D natural environment that demonstrates real-time graphics rendering, procedural vegetation generation, shader-based animation, environmental simulation, and immersive first-person exploration.

## 👨‍💻 Developer

**Ishan Mall**

Independent Software & Application Developer

- GitHub: https://github.com/ishanmall
- Portfolio: https://portfolio-b1973.web.app/

## 📄 License

Three.js is distributed under the MIT License. Refer to the respective asset and dependency licenses when redistributing the project.
