# Product Specifications

## Purpose

Chatterbox is a small TCP/IP chat app. A console server relays text messages between every connected client, and a Windows desktop client lets people join a server by address and port and chat with everyone on it. It was built as a learning project and is now archived.

## Users

- **Chat Users**: People on the same network, or with a reachable server, who run the desktop client to talk to each other.
- **Server Hosts**: Whoever runs the console server for a group of clients.

## Core Features

### Desktop Client

- Connects to a server by IP address and port, defaulting to `127.0.0.1` and `8000`, with the username prefilled from the Windows user name. See [`MainWindow.xaml.cs`](src/Chatterbox/Views/MainWindow.xaml.cs).
- Shows messages in a list with an avatar, the sender's name, and the time. The user's own messages are marked `(You)`.
- Shows client notices for successful connections, failed connections, and disconnections.
- Disconnects cleanly on request, and asks for confirmation before closing the window while connected.

### Server

- Listens on a TCP port and broadcasts every received message to all connected clients. See [`Program.cs`](src/Chatterbox.Server/Program.cs).
- Announces when a user connects or disconnects, using the server name as the sender.
- Accepts `--name` (default `Chatterbox Server`) and `--port` (default `8000`) options. See [`ProgramOptions.cs`](src/Chatterbox.Server/ProgramOptions.cs).
- Logs activity with timestamps to the console and to a `logs/` folder next to the executable.

### Shared Protocol

- Each message is a JSON-serialized [`ChatMessage`](src/Chatterbox.Core/ChatMessage.cs), AES-encrypted with a key built into [`ChatEncryption.cs`](src/Chatterbox.Core/ChatEncryption.cs), Base64-encoded, and sent as one line.
- Commands in the message tell the other side when a user disconnects or the server closes.

## Scope

### In Scope

- A single public chat room per server.
- A Windows desktop client and a cross-platform console server.

### Out of Scope

- Accounts, authentication, and private messages.
- Message history or persistence beyond the server log.
- Real security: the encryption key is fixed in the source, so messages are only obscured.
- Clients for platforms other than Windows.
