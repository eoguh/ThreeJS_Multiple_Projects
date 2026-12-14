# 3D Logo Box

A rotating 3D logo built with [React Three Fiber](https://docs.pmnd.rs/react-three-fiber) and Three.js: a white cube with glossy, extruded blue "3" and "D" letters on its two front faces.

This is one of the sub projects in the [ThreeJS_Multiple_Projects](https://github.com/eoguh/ThreeJS_Multiple_Projects) collection.

<!-- Add a screenshot or GIF here once you have one:
![3D Logo Box preview](./preview.png)
-->

## Features

- Cube, base plate and letters built entirely in code, with no 3D model files
- "3" and "D" drawn as custom shapes and extruded with beveled edges
- Glossy reflections from a studio-style environment, with no external image downloads
- Continuous rotation on the x axis, at the same speed on any screen refresh rate
- Mouse controls: drag to orbit, scroll to zoom, right-drag to pan

## Tech stack

| Package | Version |
| --- | --- |
| React / React DOM | 18.3.x |
| @react-three/fiber | 8.x |
| @react-three/drei | 9.x |
| three | latest |
| Vite | dev server and bundler |

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer (this includes npm)
- [Git](https://git-scm.com/)

## Installation

This project lives inside a larger repository, so clone the whole repo and move into this folder:

```bash
git clone https://github.com/eoguh/ThreeJS_Multiple_Projects.git
cd ThreeJS_Multiple_Projects/3D_Logo_box
npm install
```

## Running the project

```bash
npm run dev
```

Vite will print a local address, usually <http://localhost:5173>. Open it in your browser.

To create a production build:

```bash
npm run build
npm run preview
```

## Controls

| Action | Input |
| --- | --- |
| Orbit | Left-click and drag |
| Zoom | Scroll wheel |
| Pan | Right-click and drag |

## Project structure

```
3D_Logo_box/
├── src/
│   ├── App.jsx        # The scene: cube, letters, lights and camera
│   └── main.jsx       # React entry point
├── index.html
└── package.json
```

## Customizing

All settings are in the scene file.

| What | Where |
| --- | --- |
| Letter shapes | `makeThree` and `makeD` (edit the points) |
| Letter thickness and bevel | the `extrude` object |
| Rotation speed | `delta * 0.6` inside `useFrame`. Change `rotation.x` to `rotation.y` to spin sideways |
| Colors | the `color` props on the materials |
| Starting camera angle | the `camera` prop on `<Canvas>` |
| Background color | `<color attach="background" ... />` |

## Troubleshooting

**Blank page and an error like `can't access property "S", N is undefined`**
Your React and `@react-three/fiber` versions don't match. Fiber 9 requires React 19, while this project uses React 18 with Fiber 8. Fix it with:

```bash
npm install @react-three/fiber@8 @react-three/drei@9 three
npm run dev -- --force
```

Use `npm ls react react-dom @react-three/fiber @react-three/drei` to check for entries marked `invalid`.

**Port 5173 is already in use**
Vite will pick the next free port and print it in the terminal.

## Notes

The logo design is an approximation of a generic "3D" cube graphic, rebuilt from scratch with code.