# Minecraft in React

A first-person voxel sandbox inspired by Minecraft, built in the browser with React and Three.js. Walk around a small 3D world, place and remove textured cubes, and build whatever you like — no install, no plugins.

**▶ Play it live: [minecraft.jmpahino.dev](https://minecraft.jmpahino.dev)**

> Best experienced on desktop: the game is controlled with mouse and keyboard.

## How to play

| Input | Action |
|---|---|
| Mouse | Look around |
| `W` `A` `S` `D` | Move |
| `Space` | Jump |
| Click | Place a cube |
| `Alt` + Click | Remove a cube |
| `1`–`5` | Select block texture |

### Block textures

| Key | Block | Texture |
|---|---|---|
| `1` | Dirt | <img src="src/imgs/dirt.jpg" width="32" alt="Dirt texture"> |
| `2` | Glass | <img src="src/imgs/glass.png" width="32" alt="Glass texture"> |
| `3` | Grass | <img src="src/imgs/grass.jpg" width="32" alt="Grass texture"> |
| `4` | Log | <img src="src/imgs/log.jpg" width="32" alt="Log texture"> |
| `5` | Wood | <img src="src/imgs/wood.png" width="32" alt="Wood texture"> |

The selected texture is highlighted in the hotbar at the bottom of the screen.

## Tech stack

- **[React 18](https://react.dev/)** — UI and component structure (Create React App)
- **[Three.js](https://threejs.org/)** via **[@react-three/fiber](https://docs.pmnd.rs/react-three-fiber)** — declarative 3D rendering
- **[@react-three/drei](https://github.com/pmndrs/drei)** — helpers such as the sky and first-person controls
- **[@react-three/cannon](https://github.com/pmndrs/use-cannon)** — physics: the player is a dynamic body affected by gravity, with collision against the ground and cubes
- **[Zustand](https://github.com/pmndrs/zustand)** — lightweight global state for the placed cubes and the selected texture
- **[nanoid](https://github.com/ai/nanoid)** — unique IDs for every cube

## How it works

- The scene is a React Three Fiber `<Canvas>` with a sky, ambient light and a physics world.
- `Player` is a physics sphere driven by keyboard input; the camera follows its position every frame, so movement and jumping feel physical rather than scripted.
- Clicking a face of an existing cube (or the ground) adds a new cube next to it in the Zustand store; `Alt` + click removes it. Each cube keeps the texture that was selected when it was placed.
- Textures are loaded with Three.js `TextureLoader` using `NearestFilter`, which keeps the pixelated look instead of blurring it.

## Project structure

```text
src/
├── App.js                  # Canvas, sky, physics world and HUD
├── components/
│   ├── Cube.js             # A single placeable/removable cube
│   ├── Cubes.js            # Renders every cube from the store
│   ├── FirstPointView.js   # First-person camera controls
│   ├── Ground.js           # Ground plane with grass texture
│   ├── Player.js           # Physics body + keyboard movement
│   └── Textures.js         # Texture hotbar (keys 1-5)
├── hooks/
│   ├── UseKeyboard.js      # Maps key codes to game actions
│   └── UseStore.js         # Zustand store: cubes + selected texture
└── imgs/                   # Block textures
```

## Run it locally

Requirements: [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/chemokita13/minecraft-reactjs.git
cd minecraft-reactjs
npm install
npm start
```

Then open [http://localhost:3000](http://localhost:3000).

Other scripts:

```bash
npm run build   # production build into build/
npm test        # test runner
```

## Known limitations

- Worlds are not saved yet: refreshing the page resets the scene (`saveWorld` / `loadWorld` in the store are placeholders for a future iteration).
- Desktop only — there are no touch controls.

## About

Personal project by [José María Pahino Leibu](https://jmpahino.dev), built in 2023 while learning React Three Fiber and 3D on the web. Minecraft is a trademark of Mojang Studios; this is a fan-made learning project, not affiliated with Mojang or Microsoft.
