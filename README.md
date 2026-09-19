# Custom TitleBar with ElectronJS

A cross-platform desktop application built with Electron, CSS, and JavaScript that renders a frameless window with a custom title bar and IPC-driven window controls for minimize, maximize, and close actions.

## Features

- Frameless Window: Renders a borderless desktop application window with a hidden default title bar.
- Custom Title Bar: Displays a minimalist custom title bar styled with CSS.
- Window Controls: Communicates via IPC preload scripts to execute close, minimize, and maximize actions.
- Cross-Platform Support: Runs on Windows, macOS, and Linux using Electron.

## Tech Stack

- Electron
- JavaScript
- CSS

## Installation

```bash
git clone https://github.com/xreactivee/custom-titlebar-with-electronjs.gitcd custom-titlebar-with-electronjs
npm install
```

## Usage

Start the application:
```bash
npm start
```

- Title Bar: When the application starts, a custom title bar is displayed in the frameless window.
- Window Controls: Click the minimize, maximize, or close buttons to trigger IPC window actions.

## License

MIT License