# Project Guidelines for AI Assistant

## Tech Stack
- **Language**: Rust
- **UI Framework**: Slint (`ui/` directory)
- **Build Tool**: Cargo (`build.rs`)

## Project Structure
- `src/main.rs`: Entry point.
- `ui/app-window.slint`: Main window containing sidebar drawer and view router.
- `ui/components/`: Modular Slint components (`calculator-window.slint`, etc.).

## Coding Standards
- Always use dark mode themes (`#1a202c` background).
- Modularize new UI views into separate `.slint` files inside `ui/components/`.
- Keep business logic separated in `src/` modules as the app grows.