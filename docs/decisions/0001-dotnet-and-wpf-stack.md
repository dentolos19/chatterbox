# 0001. .NET and WPF Stack

- Status: Accepted
- Date: 2026-11-28

## Context

The conventions favor TypeScript with Bun, or Python with uv. Chatterbox is an existing Windows desktop chat client with a console server, written in C# on .NET 8 with WPF, and the repository is archived.

## Decision

Keep C#, .NET 8, and WPF for the client, and .NET 8 for the shared library and the server. The `Justfile` wraps the .NET CLI: `dotnet restore`, `dotnet run`, `dotnet build`, and `dotnet format`. Rewriting the client as a web or cross-platform app was not considered worthwhile for an archived project.

## Consequences

- The client targets `net8.0-windows` and runs only on Windows. Building it on Linux or macOS needs `EnableWindowsTargeting=true`.
- Formatting follows `dotnet format` with the root `.editorconfig` instead of Bun or Ruff.
