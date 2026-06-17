# MIMUW SIK Bomber Robots

Networked Bomberman-style multiplayer game with custom protocol handling, client-server communication and graphical interface integration.

The project implements a turn-based multiplayer game where players control robots, move around the board, place bombs, block fields and receive synchronized game-state updates. The implementation focuses on networking, binary message serialization, deterministic game-state processing and communication between the game server, clients and GUI.

## What this project demonstrates

* C++ implementation of a multiplayer client-server game,
* TCP communication between players and the game server,
* UDP communication with the graphical interface,
* custom binary protocol serialization and deserialization,
* deterministic turn-based game-state processing,
* command-line configuration,
* practical systems and network programming.

## Repository structure

* `cpp/` — main C++ implementation,
* `c/` — alternative C scaffold provided for the assignment,
* `src/` — Rust GUI and verifier tooling provided with the original task setup,
* `assets/` — graphical assets used by the GUI,
* `task-description-PL.md` — original Polish task description.

## Technologies

* C++
* TCP / UDP networking
* Custom binary protocol
* Rust tooling for GUI and verification

## Notes

This is a university coursework project from the Computer Networks course at MIMUW. The original task description is preserved separately in Polish, while this README summarizes the repository from a portfolio perspective.
