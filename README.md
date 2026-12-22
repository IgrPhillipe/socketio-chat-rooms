# Socket.IO Chat Rooms

Real-time chat with user-created rooms and in-memory messages.

## Features

- Room list shared with every connected client
- Real-time messages per room
- Sign-in with first and last name
- Switch to connect and disconnect the socket

## Stack

- **Frontend:** React 18, TypeScript, Vite 4, Tailwind CSS 3
- **Backend:** Node.js, Express, Socket.IO 4, TypeScript

## Setup

Requires Node.js and Yarn.

```bash
git clone git@github.com:IgrPhillipe/socketio-chat-rooms.git
cd socketio-chat-rooms
yarn --cwd server install
yarn --cwd client install
yarn --cwd client add uuid
yarn --cwd server start
yarn --cwd client dev # second terminal
```

App: `http://localhost:5173/chat`. API: `http://localhost:3001`.

## Status

Unmaintained. Built in 2023.

Known issue: `uuid` is missing from `client/package.json`.

## License

[MIT](LICENSE)
