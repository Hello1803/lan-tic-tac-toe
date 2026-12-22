# LAN Tic-Tac-Toe

A lightweight HTML5 multiplayer Tic-Tac-Toe game built for [Universal Game Runner (UGR)](https://github.com/Hello1803/UniversalGameRunner), an Android game runner developed as a companion platform.

Play with a friend on the same local Wi-Fi network, without a separate online matchmaking service.

## Features

- Two active players on a shared 3×3 board.
- Host plays X; the first guest plays O.
- Additional connected guests can spectate.
- Host-authoritative move validation and synchronized game state.
- Win and draw detection, plus host-controlled round resets.
- Responsive mobile layout and portrait orientation.
- Vanilla HTML, CSS and JavaScript; no build step.

## Requirements

- [Universal Game Runner source and documentation](https://github.com/Hello1803/UniversalGameRunner).
- A UGR build with LAN multiplayer support (v0.7+ recommended).
- Two Android devices connected to the same Wi-Fi network or hotspot.

Check [UGR Releases](https://github.com/Hello1803/UniversalGameRunner/releases) for an APK when one is available. If no APK has been published, build UGR from its source repository.

## How to play

1. Obtain [the ready-to-import game ZIP](releases/lan-tic-tac-toe.zip).
2. Import the same ZIP into UGR on both devices and launch the game.
3. Open the runner's LAN menu and host a room on one phone.
4. Join that room on the second phone using UGR's connection details.
5. The host (X) takes the first turn; the first guest (O) takes the second.
6. The host can select **New round** after a match.

## UGR integration

The game communicates directly with the injected `window.GameRunnerLan` bridge, rather than loading a separate SDK file. UGR handles room hosting, joining and message transport. The host validates moves, decides the result and broadcasts the authoritative board to guests.

See [integration notes](docs/UGR-INTEGRATION.md).

## Repository structure

```text
lan-tic-tac-toe/
├── index.html
├── style.css
├── game.js
├── game.json
├── README.md
├── CHANGELOG.md
├── docs/
│   └── UGR-INTEGRATION.md
├── tests/
│   └── game.test.js
└── releases/
    └── lan-tic-tac-toe.zip
```

## Development and testing

Serve the directory using `python -m http.server 8000` for a browser preview. A normal browser does not provide the UGR LAN bridge; actual multiplayer needs UGR.

Run the mocked bridge tests using Node.js:

```sh
node --test tests/game.test.js
```

To package an updated game, create a ZIP containing only the four game files at its root:

```sh
zip lan-tic-tac-toe.zip index.html style.css game.js game.json
```

## Limitations

- LAN only; standalone browser multiplayer and online matchmaking are not implemented.
- No single-player AI, host migration or dedicated player replacement mechanism.
- The game requires the runner to relay host moves back to its host-side message handler.
- Device-to-device testing is recommended before marking a release as stable.

## License

No license was supplied with the original ZIP. No open-source license is added by default.
