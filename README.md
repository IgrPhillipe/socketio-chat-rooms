# Socket.IO Chat Rooms

Real-time chat rooms over WebSockets: a React client creates rooms and exchanges messages through a Socket.IO server that keeps rooms and messages in memory.

## Features
- Status page with a switch to connect or disconnect the socket
- User sign-in with first and last name, stored in `localStorage`
- Create chat rooms and see them listed for every connected client
- Send messages to a room and receive other users' messages in real time
- In-memory rooms, users and messages on the server (reset on restart)

## Tech Stack
- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, React Router, Socket.IO client
- **Backend:** Node.js, Express, Socket.IO, TypeScript, ts-node, nodemon
- **Tooling:** ESLint (Airbnb config)

## Getting Started

### Prerequisites
- Node.js, Yarn

### Installation
```bash
git clone git@github.com:IgrPhillipe/socketio-chat-rooms.git
cd socketio-chat-rooms/server
yarn install
cd ../client
yarn install
```
The client imports `uuid`, which is not declared in `client/package.json`; if Vite cannot resolve it, run `yarn add uuid` in `client`.

### Running
```bash
# Terminal 1: Socket.IO server on port 3001
cd server
yarn start

# Terminal 2: Vite dev server
cd client
yarn dev
```
The status page is served at `/` and the chat at `/chat`. The client connects to `http://localhost:3001`.

Other client scripts:
- `yarn build` / `yarn preview`: type-check, build for production and serve the build

## Project Structure
```text
server/src/server.ts    Socket.IO server: join-room and new-message events
client/src/pages/       Status and Chat pages
client/src/components/  chat list, messages, user form, switch
client/src/context/     socket and user providers
```

## Context
Study project from March 2023, built to practice real-time communication with WebSockets and Socket.IO. No longer maintained.

## License
MIT. See [LICENSE](LICENSE).
