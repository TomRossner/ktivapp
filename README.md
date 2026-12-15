# KtivApp - Transcript Desktop App

A desktop transcription tool built with Electron, React, and Vite.

## Prerequisites

- Node.js (v18 or higher)
- npm or yarn

## Installation

1. Install dependencies:
```bash
npm install
```

## Development

### Option 1: Run with hot reload (Recommended)

This will start the Vite dev server and Electron together:
```bash
npm run electron:dev
```

### Option 2: Run separately

Terminal 1 - Start Vite dev server:
```bash
npm run dev
```

Terminal 2 - Start Electron:
```bash
npm run electron
```

## Building

Build the React app for production:
```bash
npm run build
```

Build the Electron app (removes the previous `dist-electron` output, then creates installers):
```bash
npm run dist
```

This will create platform-specific installers in the `dist-electron` folder:
- Windows: NSIS installer
- macOS: DMG file
- Linux: AppImage

## Project Structure

```
├── electron/          # Electron main process files
│   ├── main.js       # Main process entry point
│   └── preload.js    # Preload script
├── src/              # React application source
├── public/           # Static assets
├── dist/             # Production build output (generated)
├── dist-electron/    # Electron build output (generated)
└── vite.config.mjs   # Vite configuration
```

## Scripts

- `npm run dev` - Start Vite dev server
- `npm run build` - Build React app for production
- `npm run electron` - Start Electron (requires dev server running)
- `npm run electron:dev` - Start both Vite and Electron together
- `npm run dist` - Clean `dist-electron`, then build and package the Electron app
- `npm run clean:dist` - Remove the `dist-electron` folder
- `npm run electron:dist` - Build and package the Electron app (without cleaning first)
- `npm run electron:pack` - Package the Electron app with electron-builder (without rebuilding the React app)
- `npm run preview` - Preview production build
- `npm test` - Run tests with Vitest (no test files yet, so this currently exits with an error)

## Technologies

- **Electron** - Desktop app framework
- **React** - UI library
- **TypeScript** - Typed JavaScript for the React source
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first styling
