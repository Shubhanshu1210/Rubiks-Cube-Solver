# Rubik's Cube Solver

A React + Vite web app that lets users enter a Rubik's Cube state and generate solving moves using a cube-solving algorithm.

Live demo: https://shubhanshu1210.github.io/Rubiks-Cube-Solver/

## Overview

This project is a browser-based cube solver and visualizer. It includes:

- Interactive cube face input
- Color-based cube state mapping
- Position selection flow
- Algorithm generation for solving moves
- Visual cube representation and move playback
- GitHub Pages deployment support

## Tech Stack

- React
- Vite
- JavaScript
- CSS
- GitHub Pages

## Features

- Choose cube state using face colors
- Solve using generated move instructions
- View algorithm steps in a step-by-step interface
- Replay/reset the cube state
- Responsive front-end experience

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Then open the local Vite URL shown in the terminal.

### Build for production

```bash
npm run build
```

### Deploy to GitHub Pages

```bash
npm run deploy
```

This uses `gh-pages` to publish the contents of the `dist` folder.

## Project Structure

```text
cuber/
├── public/
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── components/
│   └── main.jsx
├── package.json
├── vite.config.js
├── index.html
└── README.md
```

## Notes

This project was designed as a front-end cube solving demo and is suitable for portfolio, learning, and resume showcase purposes.

## License

This project is available for educational and portfolio use.
