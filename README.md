# WebGL 2 & WebGPU 3D Browser Game Stage Benchmarks

Open MIT reference dataset and architecture notes for running zero-download 3D WebGPU and WebGL 2 games smoothly inside desktop and mobile browsers without layout shift or tab OOM crashes.

## Live Production Benchmarks

1. **Aftershock 3D Destruction Sandbox** — [Aftershock Game](https://aftershockgame.org/) (`https://aftershockgame.org/`)
   - Click-to-Play WebGPU destruction sandbox stage with lazy adapter initialization, structural fracture physics guides, and keyboard/mouse control reference.
2. **Vectra Games 3D Browser Portal** — [Vectra Games](https://vectragames.com/) (`https://vectragames.com/`)
   - Instant-play 3D WebGL browser game collection built around a zero-CLS 16:9 stage and 34px toolbar, including lightweight reflex & 3D arcade stages such as [Mosquito Game 3D](https://vectragames.com/game/mosquito-game).

## Dataset Files

- [`data/stage-benchmarks.json`](data/stage-benchmarks.json) — WebGPU / WebGL 2 rendering profiles, memory budgets, and lazy-loading telemetry hooks.
- Static HTML Reference Page: `https://yangjia23.github.io/webgl-webgpu-3d-browser-games-benchmarks/`


## 3. Instanced Swarm & Spatial-Hash Collision Profile — Mosquito Game (Spawn v100)

- **Live WebGL Build**: **[Mosquito Game — Play Free Online](https://mosquitogame.org/)** (also mirrored in the [Vectra Games Mosquito Game stage](https://vectragames.com/game/mosquito-game))
- **Rendering & Simulation Budget**:
  - **100+ active 3D agents** rendered via single-mesh GPU instancing (`InstancedMesh` transform matrix buffer updates per tick) to hold **60 FPS** on integrated laptop GPUs and mobile Safari/Chrome.
  - **Uniform 3D spatial grid hashing** keeps swat/avoidance broadphase checks $O(N)$ instead of $O(N^2)$ across dense swarm waves.
  - **Zero-install cold start**: boots directly in the viewport with zero sign-up or external binary downloads at [mosquitogame.org](https://mosquitogame.org/).

## License

MIT
