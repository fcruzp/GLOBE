# GitHub Globe Clone

A faithful reproduction of the [GitHub Globe](https://github.blog/engineering/engineering-principles/how-we-built-the-github-globe/), built with Three.js and WebGL. This project recreates the iconic 3D globe that visualizes GitHub activity around the world, featuring atmospheric glow effects, interactive controls, and the signature GitHub aesthetic.

![GitHub Globe](https://github.blog/wp-content/uploads/2021/05/globe-hero.png?fit=1354%2C780)

## Features

- **🌍 3D Earth Globe** - Procedurally generated Earth texture with simplified continents
- **✨ Atmospheric Glow** - Custom GLSL shaders creating the signature blue halo effect
- **🔵 Activity Points** - 500 animated points in GitHub blue (#58a6ff) and green (#2ea043) representing global activity
- **⭐ Star Field** - 2000 stars creating a realistic space background
- **🖱️ Interactive Controls** - Smooth orbit controls with auto-rotation, damping, and zoom
- **📱 Responsive Design** - Adapts to any screen size
- **🎨 GitHub Theme** - Authentic GitHub dark mode color scheme

## Tech Stack

- **Three.js** - 3D graphics library
- **GLSL Shaders** - Custom vertex and fragment shaders for atmospheric effects
- **HTML5/CSS3** - Modern web standards
- **JavaScript (ES6+)** - Clean, modular code

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools required - runs directly in the browser!

### Running Locally

1. **Clone or download** this repository

2. **Start a local server** (required for loading textures):
   ```bash
   # Using Python 3
   python3 -m http.server 8000

   # Using Python 2
   python -m SimpleHTTPServer 8000

   # Using Node.js (if http-server is installed)
   npx http-server -p 8000
   ```

3. **Open your browser** and navigate to:
   ```
   http://localhost:8000
   ```

4. **Interact with the globe**:
   - **Left click + drag** to rotate
   - **Scroll** to zoom in/out
   - **Right click + drag** to pan
   - Watch the auto-rotation and atmospheric effects

## Project Structure

```
├── index.html          # Main HTML file with GitHub styling
├── main.js            # Three.js implementation with all globe features
├── README.md          # This file
└── .gitignore         # Git ignore rules
```

## How It Works

### 1. Earth Sphere
The globe is created using a `SphereGeometry` with a procedurally generated canvas texture that draws simplified continent shapes.

### 2. Atmospheric Glow
The signature blue halo is achieved through custom GLSL shaders:
- **Vertex Shader**: Calculates view-dependent fresnel effect
- **Fragment Shader**: Applies the blue glow intensity based on viewing angle

### 3. Activity Points
Scattered across the globe surface using spherical coordinates, these points represent GitHub activity hotspots with smooth animations.

### 4. Star Field
A particle system creates 2000 randomly positioned stars in the background, adding depth and realism.

### 5. Animation Loop
The render loop handles:
- Auto-rotation with damping for smooth motion
- Orbit control updates
- Real-time rendering at 60fps

## Inspiration

This project is inspired by the excellent [GitHub Engineering blog post](https://github.blog/engineering/engineering-principles/how-we-built-the-github-globe/) detailing how the GitHub team built their own globe visualization. The original globe can be seen on [GitHub's homepage](https://github.com).

## Customization

You can easily customize various aspects:

- **Globe Size**: Adjust `globeRadius` in `main.js`
- **Activity Points**: Change `numPoints` to add more or fewer points
- **Colors**: Modify the color palette in the CSS and JavaScript
- **Rotation Speed**: Adjust `autoRotateSpeed` parameter
- **Star Density**: Change the number of stars in the particle system

## Browser Support

Works on all modern browsers with WebGL support:
- Chrome 56+
- Firefox 51+
- Safari 11+
- Edge 79+

## Performance

- Optimized geometry with appropriate segment counts
- Efficient shader programs
- RequestAnimationFrame for smooth 60fps rendering
- Responsive canvas resizing

## License

This is an educational project inspired by GitHub's work. All rights to the GitHub Globe design belong to GitHub, Inc.

## Acknowledgments

- [GitHub Engineering Team](https://github.blog/engineering/engineering-principles/how-we-built-the-github-globe/) for the original inspiration and detailed technical writeup
- [Three.js](https://threejs.org/) community for the amazing 3D library
- [GLSL Sandbox](http://glslsandbox.com/) for shader experimentation

---

**Enjoy exploring the GitHub Globe!** 🌍✨