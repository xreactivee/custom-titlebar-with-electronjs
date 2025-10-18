# Custom TitleBar with ElectronJS

This project is an application built with ElectronJS that features a custom title bar. Instead of the default title bar, it provides a fully customized design.

## Features

- **Custom Title Bar**: Minimalist and sleek design.
- **Window Controls**: Close, minimize, and maximize buttons.
- **Cross-Platform Support**: Works on Windows, macOS, and Linux thanks to ElectronJS.

## Installation

1. Clone or download this project:
```bash
   git clone https://github.com/xreactivee/custom-titlebar-with-electron.git
   cd custom-titlebar-with-electron
```

2. Install the required dependencies:
```bash
    npm install
```

3. Start the application:
```bash
    npm start
```

## Project Structure

```plaintext
├── src
│   ├── electron
│   │   ├── main.js       # Electron main process file
│   │   ├── preload.js    # Bridge between renderer and main process
│   ├── renderer
│   │   ├── index.html    # Application's HTML file
│   │   ├── style.css     # Application's CSS file
├── package.json          # Project dependencies and scripts
├── .gitignore            # Files ignored by Git
```

## Usage

- **Title Bar**: When the application starts, a custom title bar is displayed.
- **Window Controls**:
  - **Close**: Closes the application.
  - **Minimize**: Minimizes the application to the taskbar.
  - **Maximize**: Toggles the application between fullscreen and windowed mode.

## Development

If you want to develop this project:

1. Edit the code.
2. Test your changes by running the following command:
```bash
    npm start
```

## License

This project is licensed under the [MIT License](LICENSE).

## Contact

If you have any questions or suggestions, feel free to reach out via [GitHub Issues](https://github.com/xreactivee/custom-titlebar-with-electron/issues).