
# GLSL Vertex Wave Displacement with p5.js Integration

---

## Description
This project integrates a GLSL vertex shader for wave-like displacement with a p5.js framework. It visualizes dynamic 3D planes positioned randomly in space, each influenced by a noise-based displacement applied at the vertex level. The planes evolve over time, creating an interactive and visually striking animation.

---

## Features
- **Dynamic Shader Displacement**: A GLSL vertex shader displaces vertices using Perlin-like noise, creating organic wave patterns.
- **Interactive Controls**: Sliders allow users to adjust the number of planes and their size in real time.
- **Customizable Animation**: The animation progresses manually using the space bar, with the ability to save frames for later use.
- **3D Rendering**: Multiple planes are randomly positioned and oriented in a 3D volume for depth and visual complexity.

---

## File Structure
```
project/
├── index.html          # Main HTML file
├── sketch.js           # Main p5.js simulation logic
├── assets/
│   ├── waveVert.vert   # Vertex shader for wave displacement
│   ├── waveFrag.frag   # Fragment shader for coloring (if any)
│   └── face.jpg        # Sample image for potential texture mapping
└── README.md           # Documentation
```

---

## Key Components
### Shader Logic
- `rand(vec2 co)`: Generates pseudo-random values for noise computation.
- `noise(vec2 st)`: Smooth noise function to compute vertex displacement.
- `main()`: Applies noise-based displacement to vertex positions in the Z direction.

### p5.js Integration
- **Interactive Sliders**:
  - `numPlanesSlider`: Adjusts the number of planes rendered.
  - `planeSizeSlider`: Changes the size of each plane.
- **Manual Animation**: Use the space bar to advance the animation, and `S` to save frames.
- **Uniform Variables**:
  - `uTime`: Controls the temporal evolution of noise.
  - `uAmplitude`: Adjusts the displacement strength.
  - `uNoiseScale`: Scales the noise function for finer or coarser patterns.

---

## Setup Instructions
1. Clone or download the project folder.
2. Ensure the `assets/` folder contains `waveVert.vert`, `waveFrag.frag`, and `face.jpg`.
3. Open `index.html` in a web browser to run the simulation.

---

## Usage
- **Sliders**: Adjust the number of planes and their size to customize the visualization.
- **Keyboard Shortcuts**:
  - Press `S` to save the current frame as a PNG.
  - Press the space bar to progress the animation manually.

---

## Possible Extensions
- Add texture mapping using the `face.jpg` sample image or custom textures.
- Enhance the fragment shader (`waveFrag.frag`) for dynamic coloring or lighting effects.
- Introduce real-time camera movement for an immersive 3D experience.

