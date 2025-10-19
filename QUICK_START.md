# ⚡ Quick Start Guide

Get the chat application running in 5 minutes!

## 🎯 For Examiners

This is the fastest way to get the application running for evaluation.

---

## ✅ Prerequisites Checklist

Check if you have these installed:

```bash
# Check Node.js (need v12+)
node --version

# Check npm
npm --version
```

❌ **Don't have Node.js?** → Download from [nodejs.org](https://nodejs.org/)

---

## 🚀 Installation (3 steps)

### Step 1: Get the Code

**Option A: Clone from GitHub**
```bash
git clone https://github.com/YOUR_USERNAME/chat-bot-main.git
cd chat-bot-main/chat-app
```

**Option B: Download ZIP**
1. Download the repository ZIP
2. Extract it
3. Navigate to `chat-bot-main/chat-app` folder

### Step 2: Install Dependencies

```bash
npm install
```

This will install:
- express
- socket.io
- bad-words
- nodemon (dev only)

⏱️ *Takes about 30-60 seconds*

### Step 3: Start the Server

```bash
npm start
```

You should see:
```
Server is up on port 3000!
```

---

## 🎉 Test It!

### 1. Open in Browser

```
http://localhost:3000
```

### 2. Join a Room

- **Display name:** Alice
- **Room:** test-room
- Click **Join**

### 3. Open Second Window

- Open **new tab** or **incognito window**
- Go to `http://localhost:3000`
- **Display name:** Bob
- **Room:** test-room (same room!)
- Click **Join**

### 4. Send Messages

- Type in Alice's window → Message appears in Bob's window
- Type in Bob's window → Message appears in Alice's window

✅ **It works!** You now have a real-time chat application running.

---

## 🐛 Troubleshooting

### "Port 3000 is already in use"

**Solution 1:** Stop other apps using port 3000

**Solution 2:** Use different port
```bash
# Windows PowerShell
$env:PORT=3001; npm start

# Mac/Linux
PORT=3001 npm start
```

### "npm: command not found"

**Solution:** Node.js is not installed or not in PATH
- Install Node.js from [nodejs.org](https://nodejs.org/)
- Restart terminal after installation

### "Cannot find module 'express'"

**Solution:** Dependencies not installed
```bash
npm install
```

### WebSocket connection failed

**Solution:** 
- Check if server is running
- Refresh browser page
- Check browser console for errors (F12)

---

## 📝 Development Mode

Want to make changes? Use development mode:

```bash
npm run dev
```

This uses **nodemon** which auto-restarts the server when you edit files.

**Try it:**
1. Start with `npm run dev`
2. Edit `src/index.js`
3. Save file
4. Server restarts automatically!

---

## 🎓 Next Steps

Now that it's running:

1. **Read the Documentation**
   - [README.md](./README.md) - Full overview
   - [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) - Code architecture
   - [DEMO.md](./DEMO.md) - Testing guide

2. **Test All Features**
   - Multiple users
   - Different rooms
   - Location sharing
   - Profanity filter

3. **Deploy It**
   - See [DEPLOYMENT.md](./DEPLOYMENT.md)
   - Recommended: Render (free)
   - Get a live URL to share

4. **Customize It**
   - Modify styles in `public/css/`
   - Add features in `src/index.js`
   - See [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 🔍 Project Files Overview

```
chat-app/
├── src/index.js          ← Server code (start here)
├── public/
│   ├── index.html        ← Join page
│   ├── chat.html         ← Chat interface
│   └── js/chat.js        ← Client code
└── package.json          ← Dependencies
```

---

## ⚡ Command Cheat Sheet

```bash
# Install dependencies
npm install

# Run in production mode
npm start

# Run in development mode (auto-restart)
npm run dev

# Run on custom port
PORT=3001 npm start

# Check for errors
npm install --verbose

# Update dependencies
npm update
```

---

## 🌐 Accessing from Other Devices

Want to test on your phone or another computer?

### Find Your IP Address

**Windows:**
```bash
ipconfig
```
Look for "IPv4 Address" (e.g., 192.168.1.100)

**Mac/Linux:**
```bash
ifconfig
# or
hostname -I
```

### Access from Another Device

1. Start server: `npm start`
2. On other device, visit: `http://YOUR_IP:3000`
3. Example: `http://192.168.1.100:3000`

**Note:** Both devices must be on the same WiFi network.

---

## 📱 Mobile Testing

Test responsive design on mobile:

**Option 1: Real Device**
- Use IP address method above
- Open in mobile browser

**Option 2: Browser DevTools**
1. Open in Chrome/Firefox
2. Press F12
3. Click device icon (toggle device toolbar)
4. Select iPhone/Android

---

## 🎬 Recording a Demo

Want to show your examiner? Record your screen:

**Windows:** 
```
Win + G → Start recording
```

**Mac:**
```
Cmd + Shift + 5 → Record screen
```

**Linux:**
- Use SimpleScreenRecorder
- Or OBS Studio

---

## ✅ Pre-Submission Checklist

Before showing to examiner:

- [ ] Application starts without errors
- [ ] Can join a room
- [ ] Messages send and receive
- [ ] Multiple users work
- [ ] Location sharing works
- [ ] Code is documented
- [ ] README has your info
- [ ] (Optional) Deployed to live URL

---

## 🆘 Need Help?

1. **Check Documentation**
   - [DEMO.md](./DEMO.md) for testing
   - [DEPLOYMENT.md](./DEPLOYMENT.md) for hosting
   - [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) for code

2. **Check Console**
   - Server console (terminal)
   - Browser console (F12)
   - Look for error messages

3. **Common Issues**
   - Port already in use → Change port
   - Module not found → Run `npm install`
   - Can't connect → Check server is running

---

## 🎉 Success!

You should now have:
- ✅ Application running locally
- ✅ Tested real-time messaging
- ✅ Understanding of features
- ✅ Ready to demonstrate

**Enjoy your chat application! 🚀**

---

**Total time to get running: ~5 minutes** ⚡

