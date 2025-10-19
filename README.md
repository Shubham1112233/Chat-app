# 💬 Real-Time Chat Application

A feature-rich, real-time chat application built with Node.js, Express, and Socket.IO. This application allows multiple users to join different chat rooms and communicate instantly with real-time messaging and location sharing capabilities.

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&badgeColor=010101)

## 🌟 Features

### Core Functionality
- **Multiple Chat Rooms** - Create or join different chat rooms by entering a room name
- **Real-Time Messaging** - Instant message delivery using WebSocket technology (Socket.IO)
- **Location Sharing** - Share your current location with others in the room via Google Maps link
- **Profanity Filter** - Automatic filtering of inappropriate content using the bad-words library
- **User Management** - Real-time tracking of active users in each room
- **Unique Usernames** - Prevents duplicate usernames within the same room
- **Auto-scroll** - Automatic scrolling to the latest message
- **Timestamps** - All messages display formatted timestamps
- **Join/Leave Notifications** - System messages when users join or leave a room

### User Experience
- Clean and modern UI
- Responsive design
- Live user list in sidebar
- Message status indicators
- Button state management (prevents spam clicking)
- Auto-focus on message input after sending

## 🚀 Live Demo

**[View Live Demo](#)** *(Add your deployment URL here)*

### Demo Instructions:
1. Visit the live demo link
2. Enter your display name
3. Enter a room name (e.g., "general", "tech", "random")
4. Click "Join" to enter the chat room
5. Start chatting with other users in the same room!

**Tip:** Open multiple browser tabs with different usernames to see real-time interaction.

## 📸 Screenshots

> **Note:** See [SCREENSHOTS.md](./SCREENSHOTS.md) for detailed visual guide and instructions on adding screenshots.

### Landing Page
Users enter their display name and choose a room to join.

### Chat Interface
Real-time messaging with user list, timestamps, and location sharing.

*To add screenshots: Follow the guide in [SCREENSHOTS.md](./SCREENSHOTS.md)*

## 🛠️ Technology Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **Socket.IO** - Real-time bidirectional event-based communication
- **bad-words** - Profanity filter library

### Frontend
- **Vanilla JavaScript** - Client-side logic
- **Socket.IO Client** - WebSocket client library
- **Mustache.js** - Logic-less templating engine
- **Moment.js** - Date/time formatting
- **Qs.js** - Query string parsing
- **HTML5 & CSS3** - Structure and styling

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (v12.0.0 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- A modern web browser (Chrome, Firefox, Safari, Edge)

## 🔧 Installation & Setup

> **⚡ Want to get started quickly? See [QUICK_START.md](./QUICK_START.md) for a 5-minute setup guide!**

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/chat-bot-main.git
cd chat-bot-main/chat-app
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Run the Application

#### Development Mode (with auto-reload)
```bash
npm run dev
```

#### Production Mode
```bash
npm start
```

The application will start on `http://localhost:3000`

## 📁 Project Structure

> **📘 For detailed architecture and file explanations, see [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)**

```
chat-bot-main/
├── README.md                         # Project overview (this file)
├── DEPLOYMENT.md                     # Deployment guide
├── DEMO.md                          # Demo & testing instructions
├── PROJECT_STRUCTURE.md              # Detailed architecture
├── CONTRIBUTING.md                   # Contribution guidelines
├── SCREENSHOTS.md                    # Screenshots guide
├── LICENSE                          # ISC License
├── .gitignore                       # Git ignore patterns
│
└── chat-app/                        # Main application
    ├── src/
    │   ├── index.js                 # Main server file
    │   └── utils/
    │       ├── users.js             # User management
    │       └── messages.js          # Message formatting
    ├── public/
    │   ├── index.html               # Landing page
    │   ├── chat.html                # Chat interface
    │   ├── js/chat.js              # Client logic
    │   ├── css/styles.min.css      # Styling
    │   └── img/favicon.png         # Icon
    └── package.json                 # Dependencies
```

## 🔍 How It Works

### Architecture Overview

```
Client (Browser)                     Server (Node.js)
     │                                      │
     │  1. Connect via WebSocket            │
     ├──────────────────────────────────────>
     │                                      │
     │  2. Join room with username          │
     ├──────────────────────────────────────>
     │                                      │
     │  3. Validate & add user              │
     <──────────────────────────────────────┤
     │                                      │
     │  4. Send message                     │
     ├──────────────────────────────────────>
     │                                      │
     │  5. Broadcast to room                │
     <══════════════════════════════════════┤
     │                                      │
```

### Key Components

1. **Connection Establishment** (Socket.IO)
   - Client connects to server via WebSocket
   - Connection persists for real-time communication

2. **Room System**
   - Users can join different rooms
   - Messages are only sent to users in the same room
   - Each room maintains its own user list

3. **Message Flow**
   - Client sends message → Server validates → Server broadcasts to room → All clients receive

4. **User Management**
   - Server tracks all connected users
   - Validates unique usernames per room
   - Removes users on disconnect

## 🌐 Deployment

### Deploy to Render (Recommended)

1. Push your code to GitHub
2. Create account on [Render.com](https://render.com)
3. Click "New +" → "Web Service"
4. Connect your GitHub repository
5. Configure:
   - **Name:** your-chat-app
   - **Environment:** Node
   - **Build Command:** `cd chat-app && npm install`
   - **Start Command:** `cd chat-app && npm start`
   - **Instance Type:** Free
6. Click "Create Web Service"

### Deploy to Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-chat-app-name`
4. Push code: `git push heroku main`
5. Open app: `heroku open`

**Note:** Update `package.json` start script to: `"start": "node src/index.js"` and ensure `PORT` environment variable is used.

### Deploy to Railway

1. Push code to GitHub
2. Visit [Railway.app](https://railway.app)
3. Click "New Project" → "Deploy from GitHub repo"
4. Select your repository
5. Railway auto-detects Node.js and deploys

**📘 See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed step-by-step deployment instructions.**

## 🎯 Usage Guide

> **📘 For comprehensive testing and demo instructions, see [DEMO.md](./DEMO.md)**

### For Examiners/Testers

1. **Test Single User:**
   - Open the application
   - Enter a username and room name
   - Send messages and test location sharing

2. **Test Multiple Users:**
   - Open the app in multiple browser tabs/windows
   - Use different usernames in the same room
   - Observe real-time message synchronization
   - Test user list updates

3. **Test Room Isolation:**
   - Create users in different rooms
   - Verify messages don't cross rooms

4. **Test Edge Cases:**
   - Try duplicate usernames in the same room (should fail)
   - Test profanity filter
   - Test empty messages (should be blocked)
   - Test location sharing without permission

## 📝 API Events

### Client → Server Events

| Event | Parameters | Description |
|-------|-----------|-------------|
| `join` | `{username, room}` | Join a chat room |
| `sendMessage` | `message, callback` | Send a text message |
| `sendLocation` | `{latitude, longitude}, callback` | Share current location |
| `disconnect` | - | Leave the chat room |

### Server → Client Events

| Event | Parameters | Description |
|-------|-----------|-------------|
| `message` | `{username, text, createdAt}` | Receive text message |
| `locationMessage` | `{username, url, createdAt}` | Receive location link |
| `roomData` | `{room, users}` | Updated room info |

## 🐛 Troubleshooting

**Port already in use:**
```bash
# Change port in src/index.js or set environment variable
PORT=3001 npm start
```

**WebSocket connection failed:**
- Check if server is running
- Ensure no firewall blocking
- Check browser console for errors

**Location sharing not working:**
- Ensure HTTPS in production (browsers require it for geolocation)
- Grant location permission when prompted

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

**📘 For detailed contribution guidelines, see [CONTRIBUTING.md](./CONTRIBUTING.md)**

## 📄 License

This project is licensed under the ISC License.

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 📚 Documentation

This project includes comprehensive documentation:

| Document | Description |
|----------|-------------|
| [README.md](./README.md) | Main project overview and quick start |
| [QUICK_START.md](./QUICK_START.md) | ⚡ 5-minute quick setup guide |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Step-by-step deployment guide for multiple platforms |
| [DEMO.md](./DEMO.md) | Complete testing and demonstration instructions |
| [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) | Detailed architecture and code explanations |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Guidelines for contributing to the project |
| [SCREENSHOTS.md](./SCREENSHOTS.md) | Guide for adding screenshots and demos |
| [LICENSE](./LICENSE) | ISC License |

## 🙏 Acknowledgments

- Socket.IO for real-time communication
- Express.js for web framework
- The Node.js community

---

**⭐ If you found this project helpful, please give it a star!**

## 🔗 Quick Links

- 📘 [View Live Demo](#) *(Add your deployed URL here)*
- 📦 [Report Bug](../../issues)
- 💡 [Request Feature](../../issues)
- 📖 [Full Documentation](./PROJECT_STRUCTURE.md)


