# Belarusian Village - A-Frame VR Experience

An immersive 3D virtual reality scene featuring a Belarusian village with realistic weather effects, created using A-Frame.

## 🌟 Features

- **Custom 3D Environment**: Detailed Belarusian village model with authentic textures
- **Dynamic Weather System**:
  - Realistic rain animation (8000+ raindrops)
  - Thunder and lightning effects
  - Atmospheric fog
- **Interactive Elements**:
  - Animated chickens with built-in GLB animations
  - WASD movement controls
  - Mouse-based camera rotation
- **Advanced Lighting**:
  - Multiple light sources (ambient, directional, point)
  - Dynamic lightning flashes
  - High-quality shadow rendering (2048x2048)
- **Custom Textures**:
  - Ground with normal maps and roughness
  - Boundary walls with realistic materials
  - Custom sky texture

## 🎓 Learning Objectives Covered

This project demonstrates the following A-Frame concepts:

1. ✅ Creating a Custom Ground in A-Frame
2. ✅ Customizing the Sky and Virtual Environment
3. ✅ Customizing the Camera
4. ✅ Loading and Displaying 3D Models
5. ✅ Animating 3D Objects
6. ✅ Adding Lights and Shadows
7. ✅ Precision Lighting Using the A-Frame Inspector

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone or download this repository
2. Navigate to the project directory:

   ```bash
   cd AFrame_Group_Activity
   ```

3. Install dependencies:
   ```bash
   npm install express
   ```

### Running the Project

Start the local server:

```bash
node server.js
```

The application will be available at:

- **Local**: http://localhost:3000

Press `Ctrl+C` to stop the server.

## 🎮 Controls

- **WASD**: Move camera around the scene
- **Mouse**: Look around / rotate camera view
- **Ctrl + Alt + I**: Open A-Frame Inspector (for debugging/editing)

## 📁 Project Structure

```
AFrame_Group_Activity/
├── index.html              # Main A-Frame scene
├── server.js              # Express server for local hosting
├── package.json           # Project dependencies
├── assets/
│   ├── models/
│   │   ├── belarusian_village.glb
│   │   └── chicken.glb
│   └── texture/
│       ├── rain.jpg       # Sky texture
│       └── textures/
│           ├── coast_sand_rocks_02_diff_4k.jpg
│           ├── coast_sand_rocks_02_nor_gl_4k.exr
│           ├── coast_sand_rocks_02_rough_4k.exr
│           └── coast_sand_rocks_02_disp_4k.png
└── css/
    └── style.css
```

## 🎨 Scene Elements

### Ground

- 150x150 unit custom plane
- Coast sand and rocks texture with normal mapping
- Texture repeat: 25x25 for realistic detail

### Sky

- Custom stormy sky texture
- Dark atmospheric color (#4A5568)
- Linear fog effect (10-80 unit range)

### Lighting

- **Ambient Light**: Base illumination (0.4 intensity)
- **Directional Lights**: Main and fill lights for depth
- **Point Light**: Central village illumination
- **Lightning**: Dynamic thunderstorm effect (2-6 second intervals)

### 3D Models

- **Village Model**: 1.5x scale Belarusian village
- **Chickens**: 5 animated chickens gathered at center (3x scale)

### Weather Effects

- **Rain**: 8000 raindrops with vertical fall animation
- **Thunder**: Random lightning flashes with sky illumination
- **Fog**: Atmospheric depth and stormy ambiance

## 🔧 Technologies Used

- **A-Frame** (v1.4.2): WebVR framework
- **Express.js**: Local development server
- **Three.js**: 3D graphics (via A-Frame)
- **WebGL**: Hardware-accelerated rendering

## 📝 Notes

- Use Chrome or Firefox for best VR compatibility
- Requires WebGL-enabled browser
- Models and textures optimized for web delivery

## 👥 Credits

### Authors

- Jay Anit
- Kent Harvey Savedra
- Prince Charles Aniñon

### Resources

- A-Frame framework by Mozilla
- 3D models: Belarusian village and chicken GLB models
- Textures: Coast sand rocks 4K texture pack

## 📄 License

Educational project for ITE-18 course.

---

**Enjoy exploring the Belarusian Village! 🏘️⛈️**
