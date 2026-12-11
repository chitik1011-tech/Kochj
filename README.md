# ChessTrainer-Maia

An offline-first chess training browser extension built around local chess engines.

## Project goals

- Run chess analysis locally in the browser without depending on an external inference server.
- Integrate Maia for human-like move recommendations.
- Keep Stockfish 19 available as a separate analysis engine and fallback.
- Support configurable playing strength, move variety, and side selection.
- Keep model and engine assets local where licensing and browser constraints allow.

## Development

This repository is being initialized. The application source and verified setup commands will be added as they are imported from the working project.

### Codespaces

Open the repository in GitHub Codespaces. The development container provides Node.js 22.

Once the project files are added, follow the package-specific instructions in their respective directories.

## Important notes

- Do not commit API keys, access tokens, browser profile data, or other secrets.
- Large model binaries and generated WASM artifacts should be distributed separately (for example, through GitHub Releases or Git LFS when appropriate).
- Check the licenses of model weights, engine binaries, and third-party packages before redistributing them.

## Status

Repository scaffold only. Features listed above are project goals, not a claim that the source code is already present.
