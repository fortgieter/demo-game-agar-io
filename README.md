# Agar.io Clone - Frontend Demo

A simple Agar.IO clone demo built with HTML5 canvas and JavaScript. **Frontend-only version** optimized for Netlify deployment.

![Game Screenshot](screenshot.png)

## Features

- Single-player demo gameplay
- Mobile-optimized controls
- Responsive design
- Settings customization
- Beautiful UI

## How to Play

#### Game Basics
- Move your mouse around the screen to move your cell
- Eat food to grow your character
- A player's **mass** is the number of food particles eaten
- **Objective**: Try to get as big as possible

#### Gameplay Rules
- This is a **demo version** - no multiplayer functionality
- Eat food to grow larger
- Use split and feed buttons for mobile play
- Customize your experience with settings

## Demo Version

This is a **frontend-only demo** that showcases the game mechanics without requiring a backend server. Perfect for:

- **Portfolio projects**
- **Static hosting** (Netlify, GitHub Pages, etc.)
- **Learning purposes**
- **Offline play**

## Installation

### Option 1: Netlify (Recommended)

1. **Fork this repository**
2. **Connect to Netlify**
3. **Deploy automatically**

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/yourusername/agar.io-clone)

### Option 2: Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/agar.io-clone.git
   cd agar.io-clone
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   ```

3. **Access the game**
   Navigate to `http://localhost:8000`

## Project Structure

```
├── index.html              # Main HTML file
├── src/
│   └── client/            # Frontend assets
│       ├── css/           # Stylesheets
│       ├── js/            # JavaScript files
│       ├── img/           # Game images
│       └── audio/         # Sound effects
├── netlify.toml           # Netlify configuration
└── README.md              # This file
```

## Customization

### Adding Multiplayer
To add multiplayer functionality, you'll need:
- A backend server (Node.js, Python, etc.)
- WebSocket support
- Database for player data

### Modifying Game Logic
- Edit `src/client/js/app.js` for game mechanics
- Modify `src/client/css/main.css` for styling
- Update `index.html` for UI changes

## Deployment

### Netlify
- Automatic deployment from GitHub
- Custom domain support
- HTTPS enabled by default
- Global CDN

### Other Platforms
- **GitHub Pages**: Push to `gh-pages` branch
- **Vercel**: Connect repository and deploy
- **Firebase Hosting**: Use Firebase CLI
- **Any static hosting**: Upload files manually

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Original project by [@huytd](https://github.com/huytd)
- Maintained by [@owenashurst](https://github.com/owenashurst)
- Community contributors
