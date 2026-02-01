# Anonymous Real-Time Chat App

A simple, anonymous, real-time one-to-one chat web application for demonstration and portfolio purposes.

## Features
- No signup, login, email, or phone number
- Users remain anonymous (random username/session ID)
- Real-time one-to-one chat (WebSockets)
- Messages are not stored permanently
- Chats are cleared on disconnect
- Random pairing between online users
- Report and block button (basic)
- HTTPS support (deployment ready)
- Basic input sanitization (XSS prevention)
- Simple rate limiting (anti-spam)
- WebSocket authentication with session tokens
- No permanent storage of personal data

### Optional Enhancements
- Dark mode
- Typing indicator
- Online user counter
- Connection status

## Tech Stack
- Frontend: HTML, CSS, JavaScript
- Backend: Node.js (Express)
- WebSockets: Socket.IO
- Database: In-memory (no permanent storage)

## How to Run Locally
1. Clone the repository
2. Install dependencies: `npm install`
3. Start the server: `npm start`
4. Open `http://localhost:3000` in your browser

## Deployment
- Ready for deployment on Railway, Render, VPS, or AWS
- See DEPLOY.md for detailed instructions

## License
MIT