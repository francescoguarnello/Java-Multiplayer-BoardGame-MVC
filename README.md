# Distributed Multiplayer Board Game

Client-server multiplayer desktop implementation of the board game **My Shelfie**, developed as the final project for the **Software Engineering** course at **Politecnico di Milano** (B.Sc. in Computer Engineering).

## Implemented Features
- **Complete Game Rules:** Full implementation of the 2–4 player board game logic, personal/common objectives, scoring system, and end-game triggers.
- **Dual User Interface:** Playable via both an interactive **Command Line Interface (CLI)** and a **Graphical User Interface (GUI)**.
- **TCP Socket Networking:** Custom client-server communication protocol handling asynchronous events, disconnections, and state synchronization.
- **Concurrent Matches:** Server architecture capable of hosting and managing multiple independent game lobbies simultaneously.
- **State Persistence:** Client-side save and load functionality allowing ongoing matches to be stored on disk and resumed later.

## Architecture & Design
The codebase follows the **Model-View-Controller (MVC)** architectural pattern to ensure strict decoupling between business logic, network transport, and user interfaces:
- `model`: Core game state, board mechanics, and objective evaluation strategies.
- `network`: Client-server socket handlers, message serialization, and lobby management.
- `cli` & `gui`: Independent view implementations reacting to server state updates.
- `utils`: Shared helpers, custom exceptions, and configuration parsers.

## Tech Stack
- **Language:** Java
- **Build & Dependency Management:** Maven
- **Testing:** JUnit

## Team Members
- **Francesco Guarnello**
- **Vittorio La Rosa**
- **Marcelo Sebastian Hernandez Duenas**
- **Emanuele Fossati**
