# Real-time Chat Application

A real-time chat application built with Socket.IO, Express, and SQLite for message persistence.

## Features

- Real-time messaging using Socket.IO
- Message persistence using SQLite database
- Connection state recovery
- Clean and responsive UI
- Automatic scrolling to latest messages

## Tech Stack

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js, Express
- **Real-time Communication**: Socket.IO
- **Database**: SQLite
- **Development**: Nodemon for auto-reloading

## Prerequisites

- Node.js (v12 or higher)
- npm (Node Package Manager)

## Installation

1. Clone the repository:
```sh
git clone <repository-url>
cd chat
```

2. Install dependencies:
```sh
npm install
```

3. Start the development server:
```sh
npm run dev
```

The application will be available at `http://localhost:4000`

## Project Structure

- `index.html` - Frontend chat interface
- `index.js` - Server implementation with Socket.IO and database logic
- `chat.db` - SQLite database file (auto-generated)
- `package.json` - Project configuration and dependencies

## Database Schema

```sql
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    client_offset TEXT UNIQUE,
    content TEXT
);
```

## Features in Detail

### Real-time Communication
- Uses Socket.IO for bidirectional communication
- Implements event-based message handling
- Supports immediate message delivery to all connected clients

### Message Persistence
- All messages are stored in SQLite database
- Messages are recovered on reconnection
- Implements connection state recovery for reliability

### User Interface
- Clean and responsive design
- Fixed input form at bottom
- Alternating message background for better readability
- Auto-scrolling to latest messages

## Scripts

- `npm run dev` - Start the server with Node.js
- `npm start` - Start the server with Nodemon for development

## Dependencies

- `express`: ^4.21.2
- `socket.io`: ^4.8.1
- `sqlite`: ^5.1.1
- `sqlite3`: ^5.1.7
- `nodemon`: ^3.1.10

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.