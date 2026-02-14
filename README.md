# 🚤 Barotrauma Collaborative Sub Editor

A powerful mod that enables real-time collaborative submarine editing in Barotrauma, complete with a web-based interface for remote collaboration.

## ✨ Features

- **Real-time Multiplayer Editing**: Multiple players can edit the same submarine simultaneously
- **Web Interface**: Collaborate through your browser with a dedicated web editor
- **Change Tracking**: Automatically tracks all item movements, rotations, creations, and deletions
- **Lock System**: Prevents editing conflicts with item locking
- **Chat Integration**: Communicate with other editors in real-time
- **Session Management**: Unique session IDs for each editing session
- **Cross-Platform**: Works on Windows, Linux, and Mac

## 📋 Requirements

- Barotrauma (with Lua mod support)
- Lua For Barotrauma mod (install via Steam Workshop)
- Node.js (for web server, optional)
- Modern web browser (for web interface)

## 🚀 Installation

### Game Mod Installation

1. **Install Lua for Barotrauma**:
   - Subscribe to "Lua For Barotrauma" on Steam Workshop
   - Enable it in the game's mod menu

2. **Install the Collaborative Editor**:
   - Download this repository as ZIP
   - Extract to `Barotrauma/LocalMods/CollaborativeSubEditor/`
   - Or clone directly: `git clone https://github.com/YOUR_USERNAME/barotrauma-collab-editor.git`

3. **Enable the Mod**:
   - Launch Barotrauma
   - Go to Mods menu
   - Enable "Collaborative Sub Editor"

### Web Server Installation (Optional - for web interface)

1. **Install Node.js** from [nodejs.org](https://nodejs.org)
2. **Navigate to web server folder**:
   ```bash
   cd websocket-server
   npm install
   npm start
