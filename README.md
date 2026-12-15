# 3D Web Portfolio

An interactive 3D web portfolio built with **React**, **TypeScript**, **Vite**, and **Three.js**.

## Tech Stack

- **Framework:** React + TypeScript
- **Build Tool:** Vite
- **3D Engine:** Three.js (`three` & `@types/three`)

## Prerequisites

Before running this project, make sure you have the following installed on your machine:

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [Git](https://git-scm.com/)

## Getting Started

Follow these steps to clone the repository and run the project locally:

### 1. Clone the repository

```bash
git clone [https://github.com/](https://github.com/)<your-username>/3dWebPorto.git
```

### 2. Navigate to the project directory

```bash
cd 3dWebPorto
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Once the server is running, open your browser and go to **`http://localhost:5173/`** (or the URL displayed in your terminal).

## Troubleshooting

- **Localhost not loading:** If `http://localhost:5173/` does not open, try accessing **`http://127.0.0.1:5173/`** or check the `Network` IP address printed in the terminal.
- **Port already in use:** Vite will automatically switch to the next available port (e.g., `5174`). Check the terminal output for the active port number.

## Project Structure

```text
Deskfolk/
├── public/          # Static assets (3D models, textures, icons)
├── src/             # Source code
│   ├── App.tsx      # Main React component & Three.js scene setup
│   ├── main.tsx     # Application entry point
│   └── index.css    # Global styles
├── index.html       # HTML template
├── package.json     # Project dependencies and scripts
└── vite.config.ts   # Vite configuration
```
