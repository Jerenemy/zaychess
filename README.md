# Zaychess

A Java chess application with local play, AI matches, and online matchmaking.

## 🚀 Features

### Game Modes
- **Local Game (Hot-seat)** with automatic board flip between turns.
- **ZayBot (Serendipity engine)** with side selection and adjustable strength.
- **Online Multiplayer** via relay-server queue matchmaking.
- **Load Saved Games** and continue either **vs Human** or **vs AI**.

### New Gameplay Features
- **Draw Offers** with accept/decline flow (local and online).
- **Resign System** with confirmation dialog.
- **Rematch System** from the Game Over dialog, including synchronized online rematch requests.
- **Expanded game-over detection**: checkmate, stalemate, draw by agreement, threefold repetition, insufficient material, and 50-move rule.

### AI Improvements
- **Difficulty slider 0-10** with custom behavior at lower levels.
- **Level 0 (Passive)**: prioritizes quiet, non-capturing play when possible.
- **Level 1 (Aggressive)**: prioritizes captures when possible.
- **Level 2**: mixed passive/aggressive behavior.
- **Level 3**: mixed passive/normal/aggressive behavior.
- Improved passive/aggressive move selection to avoid weak random fallback behavior.
- Engine restart/fallback handling for resilience during failures.

### UX / UI
- **Drag-and-drop and click-to-move** input.
- **Snap-back drag animation** for invalid drops.
- **Promotion overlay** for choosing promotion piece.
- **Highlights** for last move, legal targets, check, and checkmate.
- **Captured Pieces Panel** with live material advantage score.
- **Move List Panel** with SAN move log.
- **Undo/Redo** support in local and AI games (AI mode handles both sides correctly).
- **Interactive main menu toy pieces** (drag/toss/click-to-cycle-color).
- **Styled overlays** for loading, draw offers, resignation, and game over.

### Audio
- Sound effects for move, capture, check, castle, promotion, UI click, and game over.
- Pre-cached SFX playback for lower latency.
- Bluetooth keep-alive audio workaround to reduce missed first sounds on wireless devices.

### Save / Load
- Saves to `.chesslog` using UCI move notation.
- Load replay reconstructs move types (castling, en passant, promotion, captures) from board state.

## 📁 Project Structure

- **`Chess/src/com/jeremyzay/zaychess`**: Main application code (MVC-style structure).
- **`relay-server/`**: Node.js relay server for queue-based multiplayer matchmaking.

## 🛠️ Build & Run

### Prerequisites
- **Java JDK 17+**
- **Node.js** (only needed if you run the relay server yourself)

### Build
```bash
./build.sh
```

### Run
```bash
./run.sh
```

Or manually:
```bash
java --add-modules=jdk.incubator.vector -cp bin:Chess/engines/Serendipity.jar com.jeremyzay.zaychess.App
```

### Environment Variable

| Variable | Description | Default |
|----------|-------------|---------|
| `ZAYCHESS_RELAY_SERVER` | Override relay server host/IP | `172.104.31.166` |

## 🌐 Multiplayer

1. Start the relay server.
2. Launch the app and click **Multiplayer**.
3. Wait in queue until another player joins.

## 🖥️ Relay Server (pm2)

Start:
```bash
pm2 start relay-server/server.js --name zaychess-relay
```

Useful commands:
```bash
pm2 status
pm2 logs zaychess-relay
pm2 restart zaychess-relay
pm2 stop zaychess-relay
```

Enable auto-start:
```bash
pm2 startup
pm2 save
```

Open firewall port:
```bash
sudo ufw allow 8080/tcp
```


## 🚧 Roadmap

- [x] Undo move against AI
- [x] Drag-and-Drop Support
- [x] Scaled difficulty AI
- [x] Captured pieces display
- [x] Improve UI of captured pieces panel
- [x] Modern UI with unified "squircle" buttons
- [x] Fix local game to AI loading screen bug
- [x] Close button on Game Over dialog
- [x] Sound effects
- [x] Fix sound effects on bluetooth
- [x] Make 2 new ai difficulties: 
    - [x] half passive, half aggressive
    - [x] 1/3 passive, 1/3 normal, 1/3 aggressive
- [ ] add settings where you can toggle sound on and off (or just put as button on home screen)
- [ ] add button to flip board in local mode
    - [ ] make sure it works with undo
    - [ ] animate the flip
- [ ] add sound elements to playing with home screen toy pieces
- [ ] fix bug where you can throw the pieces off the screen on the home screen
- [ ] fix bug of first sound taking a while to play
- [ ] add ai arena mode to watch ai's of different difficulties play each other
- [ ] Clock functionality
- [ ] Theme selection UI