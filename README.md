<img alt="Chatterbox" src="banner.png">

---

Chatterbox is a simple TCP/IP chat app for Windows. A console server relays messages between everyone connected to it, and a WPF desktop client joins a server by address and port to chat.

The client and server share a small .NET library that sends each message as an encrypted JSON line over a TCP connection. The project is archived.

## Features

- **Desktop Client**: Connect by IP address and port, pick a username, and chat in a single window.
- **Chat Server**: Broadcast messages to every client and announce users joining and leaving.
- **Server Options**: Set the server name and port with `--name` and `--port`.
- **Logging**: Timestamped server logs on the console and in a `logs/` folder.

## Tech Stack

- [.NET 8](https://dotnet.microsoft.com) with C# for the client, server, and shared library.
- [WPF](https://learn.microsoft.com/dotnet/desktop/wpf/) for the Windows desktop client.
- [Command Line Parser](https://github.com/commandlineparser/commandline) for the server's options.

## Getting Started

### Prerequisites

- [.NET SDK](https://dotnet.microsoft.com/download) 8.0 or newer
- [Just](https://just.systems)
- Windows for the desktop client

### Setup

1. Run `just setup` to restore packages.

   ```sh
   just setup
   ```

2. Start a server on port 8000.

   ```sh
   dotnet run --project src/Chatterbox.Server -- --port 8000
   ```

3. Run `just start` to open the client, then connect to `127.0.0.1` on port 8000.

   ```sh
   just start
   ```

## Documentation

- [Agent Instructions](AGENTS.md)
- [Product Specifications](PRODUCT.md)
- [Design System](DESIGN.md)
- [Documentation Guidelines](docs/README.md)

## License

Licensed under the [MIT License](LICENSE).
