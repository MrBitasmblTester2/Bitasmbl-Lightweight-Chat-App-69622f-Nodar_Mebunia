# Bitasmbl-Lightweight-Chat-App-69622f-Nodar_Mebunia

## Description
Build a web application that allows users to join anonymous chatrooms and exchange messages in real-time using WebSockets. The focus is on fast communication, simple interface, and responsive updates without requiring user registration.

## Tech Stack
- Express.js
- React
- SignalR

## Requirements
- Allow users to join chatrooms without authentication
- Gracefully handle disconnected users and reconnections
- Handle multiple chatrooms simultaneously
- Display messages with timestamps and user identifiers (anonymous)
- Send and receive messages in real-time using WebSockets

## Installation
Follow these steps to set up the project locally. This repository is expected to contain at least two folders: `server` (Express.js) and `client` (React).

1. Clone the repository (using the provided repo owner username):

   git clone https://github.com/MrBitasmblTester2/Bitasmbl-Lightweight-Chat-App-69622f-Nodar_Mebunia.git
   cd Bitasmbl-Lightweight-Chat-App-69622f-Nodar_Mebunia

2. Install and configure the server (Express.js):

   cd server
   npm install

   # Install Express and SignalR client package if needed for server-side logic
   npm install express @microsoft/signalr

   # Optional: create a basic .env for the server to set the PORT
   # Example .env content:
   # PORT=5000

3. Install and configure the client (React):

   cd ../client
   npm install

   # Install the official SignalR JavaScript client for realtime WebSocket support
   npm install @microsoft/signalr

   # Optional: environment variables for the client can be set using REACT_APP_* variables
   # Example .env:
   # REACT_APP_API_URL=http://localhost:5000

Notes:
- The instructions above use npm. Ensure Node.js and npm are installed on your machine.
- Do not add additional global dependencies unless required by your local setup.

## Usage
Start the backend and frontend during development as separate processes.

1. Start the server (Express.js):

   cd server
   npm start

   # Or, if a start script is not provided, use:
   node index.js

   The server should listen on the configured PORT (commonly 5000).

2. Start the client (React):

   cd ../client
   npm start

   The React development server typically runs on http://localhost:3000 and will connect to the backend API and SignalR/WebSocket endpoints.

3. Open the client in your browser (e.g., http://localhost:3000) to join or create anonymous chatrooms and exchange messages in real-time.

Behavioral notes (based on requirements):
- Users join chatrooms without authentication.
- Real-time messaging is handled through SignalR (WebSocket transport) between client and server.
- Reconnection and disconnected user handling should be implemented on the client using SignalR connection lifecycle handlers.

## Implementation Steps
1. Scaffold project directories: create `server/` for Express.js code and `client/` for React code.
2. Initialize Node projects:
   - In `server/`: run `npm init -y`, install `express` and any other minimal middleware.
   - In `client/`: scaffold a React app (e.g., create-react-app or similar) and install `@microsoft/signalr`.
3. Implement a minimal in-memory data model on the server to represent chatrooms and recent messages (no persistence required): e.g., an object mapping room IDs to arrays of messages.
4. Create Express endpoints to list and inspect chatrooms (see API Endpoints section). Keep these endpoints minimal and optional; primary messaging is real-time.
5. Implement a SignalR-compatible real-time handler:
   - Use the SignalR JavaScript client on the React side to open a connection to the server's SignalR/WebSocket endpoint.
   - On the server side, implement WebSocket/SignalR-compatible message dispatching that broadcasts messages to clients in the same room.
6. Implement anonymous user identifiers:
   - Generate short client-side anonymous IDs on connection (e.g., UUID fragment) and send along with messages.
   - Do not require user registration or authentication.
7. Message format: include timestamp (ISO 8601) and anonymous identifier for each message. Store messages in the server in-memory history per room and broadcast them to room members.
8. Handle multiple chatrooms:
   - Support joining/leaving rooms via the SignalR connection (e.g., connection.invoke('JoinRoom', roomId)) or by tracking room membership on the server.
   - Ensure messages are routed only to clients in the same room.
9. Implement disconnection and reconnection handling:
   - On client: subscribe to SignalR connection events (onclose, onreconnecting, onreconnected) and attempt automatic reconnection.
   - On server: detect disconnects and clean up ephemeral membership state if applicable.
10. Implement UI in React:
    - Allow users to select or create chatrooms and display message list.
    - Show timestamps and anonymous identifiers next to messages and update the message view in realtime when messages arrive.
11. (Optional) Add a short polling or REST endpoint to fetch recent message history when a user joins a room to populate initial history.
12. Test multiple browser windows to ensure multiple chatrooms and reconnection behaviors work as expected.

## API Endpoints (Optional)
These endpoints are minimal and intended to support initial room listing/history lookup. Primary messaging should use SignalR/WebSockets.

- GET /rooms
  - Method: GET
  - Very short description: Return a list of available chatroom IDs or metadata.

- POST /rooms
  - Method: POST
  - Very short description: Create a new anonymous chatroom and return its ID.

- GET /rooms/:roomId/messages
  - Method: GET
  - Very short description: Return recent message history for the given room (from in-memory store).

- (Realtime) /hub or /realtime (SignalR/WebSocket endpoint)
  - Method: WebSocket / SignalR
  - Very short description: Endpoint used by clients to send/receive messages in real-time and join/leave rooms.