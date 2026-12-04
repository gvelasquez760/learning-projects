# learning-projects

Small exercises from my university years (2013), each in its own folder.

![Public](https://img.shields.io/badge/visibility-public-green) ![Languages](https://img.shields.io/badge/languages-Java%20%7C%20C%23%20%7C%20C%2B%2B%20%7C%20JavaScript-lightgrey) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

## What it is

| Project | Language | Year | What it shows |
|---|---|---|---|
| [`mvc-adder-java`](mvc-adder-java) | Java (Swing, NetBeans project) | 2013 | The Model-View-Controller pattern: a desktop number adder (`sumador`) with a menu, a model and controllers wired to Swing views |
| [`text-game-csharp`](text-game-csharp) | C# (console) | 2013 | *The Black Tower*, a text adventure with rooms, items, combat and chance rolls, played by typing commands |
| [`ipc-shared-memory-vs-sockets-cpp`](ipc-shared-memory-vs-sockets-cpp) | C++ (Linux, POSIX) | 2013 | First message-passing implementation over TCP sockets, one thread per received message, meant to compare latency and failure rate against shared memory |
| [`google-maps-api-tests`](google-maps-api-tests) | JavaScript (HTML) | 2013 | Google Maps JavaScript API v3 trials: a map with a marker and Places autocomplete, and drawing routes with polylines |

## Stack

Each folder is independent: plain Java with Swing (Ant build from NetBeans), C# console app, C++
with POSIX sockets and pthreads, and static HTML pages with the Google Maps API.

## Getting started

Kept as an archive; these are the exercises as they were handed in, not maintained. How each one
ran:

- **mvc-adder-java**: open the folder as a NetBeans project, or `ant run` (main class
  `sumador.Main`).
- **text-game-csharp**: add `Program.cs` to a C# console project and run it (`dotnet new
  console`, replace its `Program.cs`, `dotnet run`).
- **ipc-shared-memory-vs-sockets-cpp**: on Linux, `g++ -o servidor Servidor.cpp` and
  `g++ -o cliente Cliente.cpp -lpthread`. Start `cliente` first (it listens on port 1101), then
  run `servidor` to send it messages. `Pool.h` needs a
  `Mutex.h` that is not in the repo, and the shared-memory half of the comparison was never
  committed.
- **google-maps-api-tests**: open the `.htm` files in a browser. The Google Maps API now requires
  an API key, which these pages do not send, so the maps no longer load.

## History

All four are 2013 university exercises, first committed in July 2013 to separate repositories:
`MVC_Java`, `text_game`, `mensajes_v2` (this repository, renamed) and `Google_API_test`. They were
merged here with their full commit history.

## Status

Finished; kept as an archive.

## License

[MIT](LICENSE)
