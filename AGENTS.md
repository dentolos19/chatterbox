# Agent Instructions

Chatterbox is an archived TCP/IP chat app: a WPF desktop client for Windows and a cross-platform .NET console server that share a core library. The solution is [`Chatterbox.slnx`](Chatterbox.slnx), with projects under `src/`.

## Commands

- `just setup`: Prepare the project by running `just install`.
- `just install`: Restore NuGet packages with `dotnet restore`.
- `just start`: Run the WPF client. Works only on Windows.
- `just build`: Build the solution.
- `just check`: Format with `dotnet format`, then build.

## Stack

C# on .NET 8 with WPF for the client, CommandLineParser for the server, and System.Text.Json for messages.

## Rules

- The client targets `net8.0-windows`. On Linux or macOS, set `EnableWindowsTargeting=true` in the environment before `just install`, `just build`, or `just check`. See [0001](docs/decisions/0001-dotnet-and-wpf-stack.md).
- The client and server must share the same [`Chatterbox.Core`](src/Chatterbox.Core) message format and encryption key; a change to either breaks compatibility with older builds.
- Run the server with `dotnet run --project src/Chatterbox.Server -- --port <port>`.

## Documentation

- [Product Specifications](PRODUCT.md)
- [Design System](DESIGN.md)
- [Documentation Guidelines](docs/README.md)
