# Setting-Agnostic WebXR & Desktop Multi-Room 3D World Engine — Technical Specification

> **Purpose:** This specification defines the complete technology stack, architecture, component contracts, interaction ergonomics, NPC simulation, 3D spatial UI, audio synthesis, and desktop HUD required to build a multi-room interactive WebXR (Meta/Oculus Quest + Desktop Browser) 3D world in **any setting or theme** while preserving the exact same interface, feel, and user experience.

---

## 1. Technology Stack & Project Layout

### 1.1 Core Dependencies

| Layer | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| **3D / WebXR Runtime** | `aframe` (wrapping Three.js) | `^1.8.0` | Declarative WebXR scene graph, VR session lifecycle, controller raycasters, Three.js mesh/shader/material access |
| **UI Shell & State** | `react`, `react-dom` | `^19.0.1` | 2D desktop overlay HUD, modals, room/sub-realm transition orchestration, WebGL context-loss fallback |
| **Language** | `typescript` | `^7.0.x` | Strict typing for world graph, NPC simulation, dialogue trees, and UI components |
| **Bundler & Dev Server** | `vite`, `@vitejs/plugin-react` | `^8.3.0` | Multi-page HTML entry bundling, fast dev server (`--port=3000 --host=0.0.0.0`) |
| **Styling (2D HUD)** | `tailwindcss`, `@tailwindcss/vite` | `^4.3.3` | Utility styling for the desktop HUD, modals, and transition curtains (hidden in VR) |
| **Icons (2D HUD)** | `lucide-react` | `^0.546.0` | Minimal vector icons for dock controls and modals |
| **Audio** | Native Web Audio API | Browser standard | 100% procedural ambient soundscapes and interaction SFX (zero external audio files required) |
| **Persistence** | `window.localStorage` | Browser standard | Visited rooms, audio mute preference, and autonomous NPC positions/modes/schedules |

### 1.2 Recommended Directory Structure

```text
/
├── index.html                      # Entry page for primary starting room (data-room="room_a")
├── <room_b>.html                   # Standalone HTML entry per room (data-room="room_b")
├── <chamber>.html                  # Entry page for dynamic sub-realm chamber (data-room="chamber")
├── vite.config.ts                  # Multi-page Rollup inputs + unbundled static asset copy plugin
├── src/
│   ├── main.tsx                    # Imports 'aframe', reads html[data-room], mounts <App />
│   ├── App.tsx                     # Persistent <a-scene> host, in-session room/sub-realm switcher, 2D HUD
│   ├── index.css                   # @import "tailwindcss"; + typography tokens
│   ├── world/                      # Setting-agnostic core data & simulation modules
│   │   ├── rooms.ts                # World graph, room definitions, sub-realms, terrain height & walkability
│   │   ├── dialogues.ts            # Character profiles, 4-view crop rects, branching dialogue graphs
│   │   ├── agentSim.ts             # Autonomous multi-room NPC scheduler, BFS router, social encounters, storage
│   │   └── state.ts                # Optional live world state/metrics store read by displays & dialogue callbacks
│   ├── engine/                     # A-Frame / Three.js reusable components & generators
│   │   ├── components.ts           # Core XR rig, teleportation, portals, NPC sprites, context menu, HUD boards
│   │   ├── chamberComponents.ts    # Dynamic chamber terminal, summonable/auto-fading arch, sub-realm portals, terrain
│   │   ├── sceneTemplates.ts       # Persistent scene shell + per-room / per-sub-realm markup builders
│   │   ├── textures.ts             # Procedural Canvas PBR/UI texture generators & 4-view chroma-key sprite slicer
│   │   └── audio.ts                # Procedural Web Audio ambient & SFX synthesizer
│   ├── components/                 # 2D Desktop-only React modals
│   │   ├── WorldMapModal.tsx       # Interactive SVG world graph & room directory
│   │   └── ControlsModal.tsx       # Quest VR + Desktop input cheat sheet
│   └── assets/images/              # Photorealistic 4-view character turnaround sheets (unbundled runtime URLs)
```

### 1.3 Multi-Page Vite Build Configuration

Every top-level room is exposed as its own `.html` page (e.g., `/index.html`, `/hub.html`, `/garden.html`, `/chamber.html`), each declaring `<html lang="en" data-room="<roomId>">` and loading `/src/main.tsx`.

- **Rollup Inputs:** List every room HTML file under `build.rollupOptions.input`.
- **Unbundled Asset Copy Plugin:** Because character turnaround sheets may be referenced dynamically by string path (`/src/assets/images/...`), include a `closeBundle` Vite plugin that recursively copies `src/assets` to `dist/src/assets` on production builds.
- **Dependency Optimization:** Include `['react', 'react-dom', 'react-dom/client', 'lucide-react', 'aframe']` in `optimizeDeps.include` and dedupe `react` / `react-dom`.

---

## 2. Hybrid Multi-Page + Persistent WebXR Session Architecture

A critical constraint of browser WebXR (especially Meta Quest Browser) is that **full browser page reloads terminate the active `XRSession`**, ejecting the user back to 2D browser mode. This engine solves that via a hybrid architecture:

1. **Direct URL Addressing:** Every room is a real HTML entry point (`/<room>.html?from=<prevRoom>`), so deep links, refreshes, and browser Back/Forward (`popstate`) all work natively.
2. **Single Persistent `<a-scene>`:** On initial mount, `App.tsx` mounts `<a-scene>` **once** into a dedicated isolated `<div ref={sceneMountRef} />` outside React's DOM reconciliation.
3. **In-Session Room Swap (`swapRoomInSession`):**
   - Trigger 3D in-headset fade-to-black via `world-vr-fade` (`opacity: 1, speed: 6.5`) and desktop 2D curtain.
   - After `~460ms`, replace **only** `#roomContent.innerHTML` with `buildRoomContentMarkup(targetId)`.
   - Reposition `#rig` (`object3D.position` & `object3D.rotation.y`) to the arrival `SpawnPoint` matching `targetRoom.spawnFrom[fromId] || targetRoom.defaultSpawn`.
   - Update `quest-teleport` `roomId`, controller laser `lineColor`, and scene atmospheric fog (`world-environment`).
   - Notify `agentSim.onPlayerEnterRoom(targetId, sx, sz)` so any escorting NPCs arrive alongside the player.
   - Refresh all `[raycaster]` components on the next `requestAnimationFrame` (`rcEl.components?.raycaster?.refreshObjects?.()`).
   - Sync browser URL via `window.history.pushState`, update `document.documentElement.dataset.room`, `document.title`, visited state, and ambient audio profile.
   - After `~180ms`, fade back in (`opacity: 0, speed: 5.5`).
4. **In-Session Sub-Realm Swap (`switchSubRealm`):** Inside a dynamic simulation chamber room, switching sub-realms uses the exact same `#roomContent.innerHTML` swap without leaving the chamber page or dropping WebXR.
5. **WebGL Context Loss Fallback:** Attach `webglcontextlost` / `webglcontextrestored` listeners to `sceneEl.canvas` and display a clean reload card if GPU context is lost.

### 2.1 Persistent Scene Shell Markup

```html
<a-scene
  id="worldScene"
  renderer="antialias: true; colorManagement: true; physicallyCorrectLights: true;"
  vr-mode-ui="enabled: true"
  webxr="referenceSpaceType: local-floor; optionalFeatures: local-floor, bounded-floor"
  world-environment="fogColor: #060b14; fogDensity: 0.012; exposure: 1.15">

  <!-- Persistent Player Rig -->
  <a-entity id="rig" position="x y z" rotation="0 yaw 0" quest-teleport="roomId: initialRoom;">
    <a-camera position="0 1.6 0" fov="74" look-controls="pointerLockEnabled: false" wasd-controls="enabled: false">
      <a-entity vr-fader></a-entity>
      <a-entity cursor="fuse: false; rayOrigin: mouse" raycaster="objects: .clickable; far: 65"></a-entity>
    </a-camera>
    <a-entity id="leftHand" laser-controls="hand: left"
      raycaster="objects: .clickable; far: 55; lineColor: #38bdf8; lineOpacity: 0.78"></a-entity>
    <a-entity id="rightHand" laser-controls="hand: right"
      raycaster="objects: .clickable; far: 55; lineColor: #38bdf8; lineOpacity: 0.78"></a-entity>
  </a-entity>

  <!-- Persistent 3D Spatial Context Command Menu & Agent Locator -->
  <a-entity id="contextCommandMenu" context-command-menu></a-entity>

  <!-- Swappable Active Room / Sub-Realm Container -->
  <a-entity id="roomContent">
    <!-- Room geometry, portals, teleport-floor, teleport-pads, props, and: -->
    <a-entity id="dynamicAgentHost" room-agent-manager="roomId: initialRoom"></a-entity>
  </a-entity>
</a-scene>
```

---

## 3. World Data Model, Analytical Terrain & Navigation Graph

### 3.1 Core TypeScript Interfaces (`src/world/rooms.ts`)

```ts
export type RoomId = string;        // Union of all top-level room IDs
export type SubRealmId = string;    // Union of dynamic chamber programs (always includes a standby ID, e.g. 'standby')

export interface RoomBounds {
  minX: number;
  maxX: number;
  minZ: number;
  maxZ: number;
}

export interface ObstacleBox {
  minX: number;
  maxX: number;
  minZ: number;
  maxZ: number;
}

export interface SpawnPoint {
  position: [number, number, number]; // [x, y, z] in meters
  rotationY: number;                  // Initial yaw in degrees
}

export interface RoomDefinition {
  id: RoomId;
  file: string;                       // Standalone HTML filename (e.g. 'index.html', 'courtyard.html')
  title: string;                      // Full display name
  shortTitle: string;                 // Compact label for dock & map
  zoneLabel: string;                  // Secondary location subtitle (e.g. 'Floor 1 · West Wing')
  summary: string;
  accentHex: string;                  // Per-room UI, portal, and VR laser accent color
  connections: RoomId[];              // Directly connected room IDs
  bounds: RoomBounds;                 // Walkable AABB perimeter
  obstacles: ObstacleBox[];           // Blocked interior AABB footprints
  defaultSpawn: SpawnPoint;
  spawnFrom: Partial<Record<RoomId, SpawnPoint>>; // Directional arrival spawn per connected neighbor
  mapPos: { x: number; y: number };   // Normalized 0..100 coordinates for SVG World Map
}

export interface SubRealmDefinition {
  id: SubRealmId;
  group?: string;                     // Optional cluster/realm grouping (e.g. 'realm_a', 'realm_b')
  title: string;
  shortTitle: string;
  subtitle: string;
  accentHex: string;
  fogColor: string;
  fogDensity: number;
  bounds: RoomBounds;
  defaultSpawn: SpawnPoint;
  spawnFromSubRealm: Partial<Record<SubRealmId, SpawnPoint>>;
}
```

### 3.2 Shared Analytical Elevation & Surface Queries

To guarantee 100% flush placement of props, architecture, NPCs, seating pads, and VR teleport landings—without expensive per-frame physics/mesh raycasts—every uneven room or outdoor sub-realm exposes a pure analytical height function:

- `getRoomFloorHeight(roomId, x, z, subRealmOverride?): number`
  - Returns exact Y elevation at `(x, z)`.
  - Supports elevated walkable structures (bridges, piers, boardwalks, platforms) via `Math.max(terrainY, deckY)` inside explicit coordinate boxes.
  - Supports swimmable/wadeable water buoyancy by clamping minimum Y (e.g., `Math.max(seabedY, -1.04)`) so the player's camera (`+1.6m`) stays comfortably above the water surface (`y ≈ 0`).
- `isPointInWater(roomId, x, z, subRealmOverride?): boolean`
  - Used for water splash SFX on teleport, hiding NPC contact shadows in water, lifting NPC selection rings to the water surface, and enabling gentle buoyancy bobbing.
- `isPointWalkable(roomId, x, z): boolean`
  - Validates `(x, z)` against `bounds` (or active `SubRealmDefinition.bounds`), optional radial/curved room perimeters, `obstacles[]` AABBs, and hazard exclusion zones (e.g., solid pillars or impassable pits).

---

## 4. Input Mapping & Comfort-First Locomotion System

The engine intentionally disables continuous joystick/WASD walking (`wasd-controls="enabled: false"`) to eliminate VR motion sickness. All movement uses **instant comfort-blink teleportation** + **30° snap-turning**.

### 4.1 Complete Input Matrix

| Action | Meta / Oculus Quest (WebXR) | Desktop Browser |
| :--- | :--- | :--- |
| **Aim & Teleport (Free / Water / Magnetic Pads)** | Push Left or Right thumbstick forward (`axisY < -0.45`) → aim arc → release (`axisY > -0.25`) | Left-click walkable floor, water, or teleport/seating pad (drag `<= 8px` filter) |
| **Snap Turn (30°)** | Right thumbstick Left / Right (`|axisX| > 0.65`, reset `< 0.25`, only when `|axisY| < 0.35`) | `Q` / `E` or `ArrowLeft` / `ArrowRight` |
| **Look Around** | Natural 6DoF HMD head tracking | Hold Left Mouse + Drag (`look-controls`, `pointerLockEnabled: false`) |
| **Primary Interact (Quick NPC Greeting, Portals, Switches, UI Buttons)** | Point laser + Pull Trigger | Left-click object |
| **Context Command Menu (NPC Dialogue, Follow Me, Room/Arch Commands)** | `B` button (Right controller) or `Y` button (Left controller) — 240ms debounce | `C` key, Right-click on `<canvas>`, or **Commands** dock button |
| **Toggle Bottom Dock / World Map / Close Modals** | *(2D HUD hidden in VR)* | `H` (toggle dock), `M` (toggle World Map), `Esc` (close modals) |

### 4.2 Parabolic Teleportation Arc Specification (`quest-teleport`)

- **Origin & Direction Alignment:** Reads the exact world-space ray from `laser-controls`'s active `raycaster.ray` (fallback: hand `object3D` forward `-Z`), then pitches the launch vector upward by **exactly `+10°`** around the horizontal right axis (`cross(dir, UP)`), offsetting origin forward by `0.045m` to start cleanly at the controller tip.
- **Ballistic Curve Parameters:**
  - `speed = 14.0 m/s`, `gravity = -5.4 m/s²` (subtle, readable near-straight arc with comfortable reach up to ~25m).
  - `maxT = 2.65s` in large open chambers, `1.85s` in interior rooms.
  - Terrain-aware ray-marching (`64` steps open / `48` steps interior) comparing `sy <= getRoomFloorHeight(roomId, sx, sz)`, refined via **5 iterations of binary search** for flush landing on sloped terrain.
  - Visualized via a 32-vertex `THREE.Line` + ground reticle group (outer ring `0.28–0.36m`, inner dot `0.11m`, translucent vertical cone beam `0.55m` tall).
- **Color Coding:**
  - Valid free ground: `#38bdf8` (cyan-blue)
  - Invalid / blocked ground: `#f97316` (orange)
  - Magnet-locked floor waypoint pad: `#67e8f9` (bright cyan, reticle scale `1.12`)
  - Magnet-locked seating pad: `#fde047` (gold, reticle scale `0.88`)
- **Comfort Blink & HMD Offset Compensation (`executeTeleport`):**
  1. Trigger fast VR blink (`opacity: 0.65, speed: 24`).
  2. After `65ms`: if landing on a seating pad with `useFaceYaw: true`, align `rig.rotation.y = targetFaceYaw - camLocalYaw` (accounting for both VR HMD yaw and Desktop `look-controls` yaw).
  3. In VR mode, subtract the user's physical horizontal HMD offset inside the guardian playspace (rotated by `rig.rotation.y`) so the user's head lands precisely on `(destX, destZ)`.
  4. Apply `rig.position.set(destX - offsetX, floorY + seatOffsetY, destZ - offsetZ)`.
  5. Clear blink (`opacity: 0, speed: 14`), play water splash or arrival chime, and dispatch `world-player-teleported`.

### 4.3 Distance-Scaled Magnetic Waypoint & Seating Pads (`teleport-pad`)

Teleport pads provide effortless snapping onto vantage points, door thresholds, chairs, sofas, benches, and cushions.

```ts
// Schema for teleport-pad
{
  accent: '#38bdf8',
  seat: false,            // Renders low-profile cushion beacon + forward orientation chevron
  seatOffsetY: -0.35,     // Camera height drop (meters) when seated
  radius: 0.36,           // Visual ring radius
  snapRadius: 1.15,       // Base magnetic capture radius (meters)
  useFaceYaw: false       // Auto-orient player to face the pad's -Z axis upon landing
}
```

- **Distance-Scaled Magnetic Formula (Anti-Self-Trap Rule):**
  - Let `playerDist = hypot(pad.x - player.x, pad.z - player.z)`.
  - If `playerDist < 1.15m`: **effective snap radius = `0`** (never traps the pad the player is currently standing or sitting on).
  - Otherwise: `effectiveSnapR = baseSnapR * clamp(0.24 + ((playerDist - 1.15) / 5.5) * 1.06, 0.24, 1.35)`.
  - In VR, pads are scored by `min(horizontalLandingDist, min3DArcDist * 1.12)` skipping the first 7 arc vertices near the hand so close pads never hijack distant aim.
  - When magnet-locked, the arc vertices smoothly bend onto the pad center using quadratic pull (`pull = frac * frac`), the pad pulses emissively, and `audio.playSnapTick(isSeat)` plays once per lock change.

---

## 5. Portals & World Transitions

### 5.1 Proximity-Gated Room Portal (`room-portal`)

Connects top-level rooms in the world graph.

- **Schema:** `{ target: RoomId, from: RoomId, accent: color }`.
- **Proximity Rule (`MAX_DOOR_DISTANCE = 2.75m`):**
  - Evaluated horizontally between camera world position and portal world position.
  - Trim lights brighten smoothly via damped interpolation when the player is within range.
  - Clicking from `> 2.75m` plays a locked double-tone, displays a 3D diegetic warning plaque directly on the door for `2.4s`, and emits `world-door-too-far` (for desktop toast).
  - Clicking within `<= 2.75m` plays the portal transition SFX, animates sliding/opening leaves (`easeOutCubic`), and dispatches `world-navigate`.
- **Overhead Signboard:** Procedurally rendered high-DPI canvas texture showing room title, accent stripe, and route path (`/<file>`).

### 5.2 Instant Inter-Sub-Realm Portal (`subrealm-portal`)

Connects large interconnected outdoor/chamber sub-worlds without proximity locking.

- **Schema:** `{ target: SubRealmId, from: SubRealmId, title: string, subtitle: string, accent: color }`.
- **Visuals:** Twin frame pillars/arch + custom GLSL swirling vortex `ShaderMaterial` (`uTime`, `uColor`, `uBoost` hover intensity) + double-sided overhead canvas banner + generous invisible raycast hitbox.
- **Interaction:** Click (filtered for drag `<= 8px`) plays portal chime SFX and dispatches `world-subrealm-switch`.

---

## 6. 4-Directional Photorealistic Billboard NPC System (`npc-sprite`)

Characters are rendered as crisp, lightweight, photorealistic **4-angle camera-aware billboards**—delivering high visual fidelity at 72–90 FPS on standalone Quest headsets without heavy skeletal meshes.

### 6.1 Turnaround Sheet Asset & Slicing Pipeline (`createDirectionalCrewTextures`)

- **Input Image:** A single horizontal 4-view studio turnaround sheet on a solid **green** (`#00FF00`) or **magenta** (`#FF00FF`) chroma-key backdrop showing `[0: Front, 1: Right Profile, 2: Back, 3: Left Profile]`.
- **Per-Character Crop Metadata:** `viewCrops: [[x0, x1], [x0, x1], [x0, x1], [x0, x1]]` in normalized `0..1` horizontal fractions so uneven column spacing never clips limbs.
- **Offscreen Canvas Processing (`512 × 768` per angle):**
  1. Extract each column slice preserving native aspect ratio (`sliceH = 720`).
  2. Apply **edge-aware chroma-key & color despill**:
     - Green key: `excessG = g - max(r, b)`; full cutout if `excessG > 38 && g > 75`; soft feathered alpha + green channel clamp (`min(g, maxRB + 8)`) for `excessG` in `14..38`; subtle fringe despill for `6..14`.
     - Magenta key: symmetric algorithm using `excessM = min(r, b) - g`.
  3. Compute the tight opaque bounding box (`alpha > 120`) of the silhouette.
  4. Uniformly scale to `targetH = 656px` (clamped by `W - 36`) and align the bottom of the feet to an exact baseline `y = 690` across all 4 angles (eliminating vertical jitter when orbiting).
  5. Optional post-cutout tinting (`holoTint`) or `'source-atop'` procedural surface overlays.
  6. Draw a crisp dark rounded nameplate (`y = 692..756`) with character Name and Role in `accentHex`.
  7. Upload to cached `THREE.CanvasTexture` (`SRGBColorSpace`, `ClampToEdgeWrapping`, `anisotropy = 8`).

### 6.2 Real-Time Orientation & Directional Switching (`npc-sprite.tick`)

- The billboard mesh (`1.22m × 1.84m`, `alphaTest: 0.14`, `side: DoubleSide`) always faces the camera horizontally (`billboard.rotation.y = camAngle`).
- The character maintains an independent logical world orientation (`facingRad`), visualized by a subtle ground ring + directional chevron.
- **Relative View Quadrant Selection:**
  ```ts
  let rel = normalizeAnglePI(camAngle - this.facingRad);
  // 0: Front (|rel| <= 45°), 1: Right (-135°..-45°), 2: Back (|rel| > 135°), 3: Left (+45°..+135°)
  ```
- **Facing Priority:**
  1. Active dialogue with player → smoothly turn toward camera (`damp * 9`).
  2. Active NPC-to-NPC conversation → turn toward partner NPC.
  3. Quick speech bubble to player → turn toward camera.
  4. Walking/moving → face velocity yaw (`atan2(dx, dz)`).
  5. Following player (idle) → face player.
  6. Idle on duty → return to `baseFacingRad`.
- **Animation Polish:** Subtle sine breathing bob (`0.015m`), walk stride bounce (`0.048m`), and water buoyancy bob (`0.045m`) with ground contact shadow automatically hidden while `isPointInWater` is true.

### 6.3 Dual-Layer NPC Interaction

- **Primary Click / VR Trigger:** Immediately turns the NPC toward the player, plays a chime, and displays a floating 3D speech bubble (`2.05m × 0.62m` above head, cycling through `quickLines[]`, auto-hides after `5.2s`). Clicking while a full dialogue is open closes the dialogue.
- **Context Command Button (`B` / `Y` / `C` / Right-Click) while pointing at NPC:** Opens the **Target Command Menu** with:
  - `OPEN DIALOGUE` → opens full branching 3D conversation panel.
  - `FOLLOW ME` / `STAY HERE` → toggles escort mode and persists coordinates.
  - `RETURN TO SCHEDULE` → restores autonomous multi-room patrol (shown when waiting/following).
  - `DUTY & TASK STATUS` → NPC speaks current mode and assignment.

---

## 7. Branching 3D Spatial Dialogue System

### 7.1 Dialogue Schema (`src/world/dialogues.ts`)

```ts
export interface DialogueChoice {
  label: string;                // Button text (max 3 choices per node)
  nextNodeId: string | null;    // Next node ID, or null to end conversation
  actionEvent?: string;         // Optional window CustomEvent dispatched on select (e.g. jump to sub-realm, trigger world action)
}

export interface DialogueNode {
  id: string;
  text: string | (() => string); // Static text OR callback reading live world state
  choices: DialogueChoice[];
}

export interface CharacterProfile {
  id: string;
  name: string;
  role: string;
  accent: string;
  photoUrl: string;
  chromaKey: 'green' | 'magenta';
  viewCrops: [[number, number], [number, number], [number, number], [number, number]];
  isPersistentAgent?: boolean;  // True for roaming multi-room NPCs; false for chamber-local NPCs
  quickLines?: string[];
  startNodeId: string;
  nodes: Record<string, DialogueNode>;
}
```

### 7.2 3D Layout & Behavior

- Mounted as a child `<a-entity>` of the NPC that rotates to face the camera (`panelRoot.object3D.rotation.y = camAngle`), offset horizontally beside the character (`x = +1.35m`) so the player can read the panel while still seeing the character clearly:
  - **Reply Board:** `1.96m × 0.78m` at `(1.35, 1.88, 0.18)` — renders Name, Role, and word-wrapped reply text onto a `960 × 384` canvas.
  - **Choice Buttons (up to 3):** `1.92m × 0.21m` stacked at `y = 1.32, 1.07, 0.82`, `z = 0.20` with hover highlight state.
  - **End Dialogue Button:** `1.15m × 0.21m` at `(1.35, 0.56, 0.20)`.
- Only **one** dialogue panel can be open globally (`world-dialogue-opened` closes any other open dialogue and closes the Context Command Menu).
- Hidden slots strip `.clickable` and trigger `refreshObjects()` on all raycasters so invisible panels never intercept clicks.

---

## 8. Autonomous Multi-Room NPC Simulation & Persistence (`src/world/agentSim.ts`)

Persistent world NPCs live in a continuous background simulation across **all rooms (loaded and unloaded)** and persist across reloads.

### 8.1 State & Schedule Schema

```ts
export type AgentMode = 'schedule' | 'following' | 'waiting';

export interface ScheduleStep {
  roomId: RoomId;
  x: number;
  z: number;
  facing: number;       // degrees
  task: string;         // Human-readable activity shown in Locator & Status
  durationSec: number;
}

export interface AgentState {
  id: string;
  roomId: RoomId;
  x: number;
  z: number;
  facing: number;
  mode: AgentMode;
  currentTask: string;
  scheduleIndex: number;
  stepStartedAt: number;
  targetX: number;
  targetZ: number;
  targetFacing: number;
  exitingToRoom: RoomId | null;
  finalDestRoom: RoomId | null;
  lastUpdatedAt: number;
}
```

### 8.2 Core Simulation Mechanics

1. **Multi-Room BFS Pathfinding (`getNextRoomStep`):** Builds an undirected adjacency map from `WORLD_EDGES` and computes the next doorway hop between any two rooms. Door anchor coordinates are derived directly from `ROOMS[inRoom].spawnFrom[towardRoom]`.
2. **Loaded vs. Unloaded Room Execution:**
   - **Loaded Room:** `room-agent-manager` subscribes to `agentSim`, dynamically mounts/unmounts `<a-entity npc-sprite>` when agents enter or exit the active room, and `npc-sprite.tick` smoothly walks agents at `1.25 m/s` (calling `completeRoomExit(id)` upon reaching an exit door anchor).
   - **Unloaded Rooms:** A `1.2s` background interval (`tickBackground`) steps unloaded agents toward their targets (`~1.35 m/s`), transitions them seamlessly across room doorways, and emits a subscriber event if an agent walks into the player's currently loaded room.
3. **Offline Time Catch-Up:** On `loadFromStorage()`, if an agent in `schedule` mode has been idle `> 8s` while the browser was closed, advance its `scheduleIndex` modulo total cycle duration and place it at the corresponding current room & station.
4. **Follow-Me Escort System:**
   - Followers track the player's camera position, maintaining a comfortable `1.75m–2.25m` buffer (`2.15 m/s` walk, `3.8 m/s` catch-up jog if `> 7.5m` away), using a deterministic per-ID angular offset so multiple followers stand side-by-side without overlapping.
   - On `onPlayerEnterRoom` / `onPlayerEnterSubRealm`, followers relocate to walkable spots around the player's arrival spawn (`findNearbyWalkable`) and persist immediately to `localStorage`.
5. **Autonomous NPC-to-NPC Social Encounters:**
   - Periodically (initial trigger `~10s`, cooldown `22–40s`), selects two available `schedule` agents—prioritizing the player's currently loaded room so the player witnesses live visits.
   - Stages: `traveling` (visitor walks across rooms to partner) → `approaching` (walks within `2.35m`) → `chatting` (faces each other, exchanges 3–4 curated or fallback lines at `4.4s` intervals via `world-agent-chatter` 3D speech bubbles).
   - Direct player interaction or orders immediately cancel any active social encounter cleanly.

---

## 9. Universal 3D Spatial Context Command Menu & Live Agent Locator (`context-command-menu`)

A single persistent A-Frame entity providing zero-clutter, context-aware VR and Desktop commands.

### 9.1 Placement & Guaranteed VR Visibility

- Placed directly along the camera's horizontal forward gaze vector at `distance = 2.15m` (`2.35m` for the wider Locator board), `yOffset = -0.08m`, rotated to face the player.
- **Anti-Occlusion Rule:** Every menu plane and locator board uses `shader: flat; transparent: true; side: double; depthTest: false; depthWrite: false` and explicit Three.js `mesh.renderOrder = 1800..1805`, ensuring NPCs, furniture, or nearby walls **never** obscure VR UI.
- Up to `7` reusable interactive command slots (`1.56m × 0.22m`, spaced `0.242m` vertically) beneath a `1.56m × 0.32m` header plaque; unused slots strip `.clickable`.

### 9.2 Context Resolution Priority

When toggled (`world-toggle-context-menu`), the menu inspects live raycaster intersections (`intersectedEls` on all `[raycaster]` entities + hovered NPC fallback) in strict priority order:

1. **Pointing at an NPC** → **NPC Target Commands** (`OPEN DIALOGUE`, `FOLLOW ME` / `STAY HERE`, `RETURN TO SCHEDULE`, `DUTY & TASK STATUS`).
2. **Inside Dynamic Chamber & Pointing at Visible Control Arch** → **Arch Target Commands** (`DISMISS ARCH`, `SUMMON ARCH CLOSER`, `EXIT TO HUB`, `END PROGRAM`).
3. **Inside Dynamic Chamber (general gaze)** → **Chamber Commands** (`ARCH · DISMISS NOW` + `ARCH · MOVE HERE` when visible, or `ARCH · SUMMON HERE` when hidden; active sub-realm group switcher shortcuts; other realm launchers; `END PROGRAM`; `AGENT LOCATOR`).
4. **Standard Room (general gaze)** → **Room-Specific Actions** (e.g., room switches, lighting cycle, direct vantage/seat teleports) + `AGENT LOCATOR` + `HOLD POSITION (<Follower>)` if escorting NPCs are active.
5. **Footer:** Always appends `CLOSE MENU`.

### 9.3 3D Live Agent Locator Board

- Selecting `AGENT LOCATOR` swaps the menu in-place to a `2.04m × 1.53m` floating holographic roster board (`depthTest: false`, `renderOrder: 1800`) displaying every persistent NPC's Name, Role, current Room/Sub-Realm, Mode Tag (`On Duty` / `Following` / `Waiting` / `Chatting`), and live task string.
- Subscribed to `agentSim` so the board texture redraws automatically in real time whenever an NPC changes rooms or starts chatting.

---

## 10. Dynamic Simulation Chamber & Summonable Control Arch Pattern

To support large explorable sub-worlds (e.g., outdoor zones, dreamscapes, virtual arenas, pocket realms) inside one dedicated room without polluting the primary world graph:

### 10.1 Chamber Lifecycle

- Entering the chamber from the main world initializes a clean **`standby`** room containing an interactive **3D Program Terminal** (`chamber-terminal`) and the exit portal back to the main world.
- Selecting a program replaces `#roomContent` with the chosen `SubRealmId` (terrain mesh, skybox, custom fog, ambient soundscape, local NPCs, inter-sub-realm portals, and a summonable Control Arch).

### 10.2 Summonable & Auto-Fading Control Arch (`arch-controller`)

In active sub-realms, the exit portal + program terminal are grouped into a single `#chamberArchGroup` entity managed by `arch-controller`:

- **Schema:** `{ autoHideSec: 22 }`.
- **Auto-Dematerialize:** Counts down `22s` of inactivity (timer resets on `mouseenter` or `click` anywhere on the Arch). When it reaches `0`, plays descending shimmer SFX, scales smoothly vertically (`scale.y: 1 → 0.02` over `0.34s`), sets `visible="false"`, and **removes `.clickable` from all descendant buttons/portals** (saving them in a `Set`) so an invisible Arch never blocks clicks or teleportation.
- **Manual Dismiss (3 Paths):**
  1. Dedicated `DISMISS ARCH` button directly on the Arch's 3D terminal console.
  2. Pointing at the Arch and pressing the Context Command button → `DISMISS ARCH`.
  3. Opening the general Chamber Context Command Menu while visible → `ARCH · DISMISS NOW`.
- **Summon (`world-summon-arch`):** Projects `3.55m` ahead of the player's horizontal gaze at `max(0.02, getRoomFloorHeight(...))`, rotates to face the player, restores `.clickable` classes, refreshes raycasters, plays ascending shimmer SFX, scales in (`scale.y: 0.03 → 1` over `0.36s`), and resets the `22s` countdown.

---

## 11. Rendering Calibration, Procedural Textures & Shaders

### 11.1 Renderer & Environment (`world-environment`)

- **Color Pipeline:** `outputColorSpace = THREE.SRGBColorSpace`, `toneMapping = THREE.ACESFilmicToneMapping`, `toneMappingExposure = 1.15`.
- **Adaptive Pixel Ratio:** Runs a one-time `detectSoftwareGl()` regex check (`/SwiftShader|llvmpipe|softpipe|Software|Basic Render/i`); clamps `pixelRatio` to `1` on software renderers and `min(devicePixelRatio, 2)` on hardware GPUs.
- **Procedural IBL:** Synthesizes an interior studio reflection cubemap via `THREE.PMREMGenerator.fromScene(...)` once on boot so metallic/glass PBR materials reflect realistic highlights without downloading HDR files.
- **Dynamic Fog:** Applies `THREE.FogExp2(fogColor, fogDensity)` and updates live whenever `roomId` or `subRealmId` changes.

### 11.2 Procedural Texture & Memory Discipline (`src/engine/textures.ts`)

- Static repeatable textures (floors, walls, stone, wood, grass, sand, skyboxes, door signs) are memoized in a module-level `Map<string, THREE.CanvasTexture>` with `anisotropy = 8`.
- Dynamic UI textures (speech bubbles, dialogue boards, context menu hover states, live locator board, live telemetry screens) **must call `.dispose()` on the previous `material.map`** before assigning a newly drawn `CanvasTexture` to prevent WebGL memory leaks during long VR sessions.
- Large terrain meshes (`holo-terrain` / `terrain-mesh`) are generated procedurally from `PlaneGeometry(size, size, segs, segs)` by displacing each vertex's Y using the exact same analytical `getRoomFloorHeight()` function, recomputing vertex normals, applying vertex-color biome blending, and attaching `teleport-floor`.

---

## 12. Zero-Asset Procedural Web Audio Engine (`src/engine/audio.ts`)

- **Autoplay & Persistence:** Persists mute state in `localStorage`. `AudioContext` is instantiated lazily on first user gesture (`unlockIfEnabled()` / `toggle()`), routed through a single `masterGain` (`0.28` active / `0.0` muted).
- **Dual Ambient Architecture:**
  1. **Interior Room Drone:** Two low-pass filtered oscillators (`sine` + `triangle`) smoothly retuned per room via `setTargetAtTime`. Automatically muted (`0.0`) inside outdoor/chamber sub-realms.
  2. **Natural / Sub-Realm Soundscape:** A seamlessly looping 4-second procedural pink-noise `AudioBuffer` passed through a `BiquadFilterNode` (`lowpass` or `bandpass`) modulated by a slow sine LFO (`0.09–0.18 Hz`) to synthesize ocean surf, wind, foliage rustle, or subterranean rumble.
- **Synthesized Interaction SFX Catalog:**
  - `playChime(fStart, fEnd)` — UI selection, teleport arrival, dialogue open/close.
  - `playSnapTick(isSeat)` — short crisp magnetic pad lock tick (`580Hz` floor / `690Hz` seat).
  - `playWaterSplash()` — envelope-shaped bandpass noise burst on water landing.
  - `playLockedTone()` — dual low descending triangle pulse when clicking an out-of-range portal.
  - `playRoomTransition()` — filtered pneumatic/whoosh noise + low latch thump.
  - `playPortalTransition()` — 4-note ascending triangle arpeggio for sub-realm jumps.
  - `playArchShimmer(materialize)` — 4-oscillator ascending/descending harmonic sweep.

---

## 13. Desktop 2D HUD & Modals (`src/App.tsx`, `src/components/`)

All 2D DOM overlays render **only when `!inVrMode`** (automatically hidden on A-Frame `enter-vr` and restored on `exit-vr`).

1. **Top-Left Location Header:** Displays World Title, Zone/Sub-Realm label, current Room/Sub-Realm name, and `/<file>.html` path in the room's `accentHex`. When inside the Dynamic Chamber, displays a compact **Program Switcher Bar** (and a secondary **Sub-Zone Bar** when inside a multi-zone realm cluster).
2. **Top-Right Transient Notice Toast:** Displays proximity hints, WebXR guidance, and system notifications; auto-dismisses after `4000ms`.
3. **Collapsible Bottom Control Dock (`H` to toggle):**
   - Horizontal scrollable room links (`<a href>` intercepted by `swapRoomInSession`, showing colored accent dot and active ring).
   - Utility group: **Commands** button (triggers 3D context menu), **World Map** button (`M`), **Audio Toggle**, **Controls Guide**, and primary **Enter VR** CTA (checks `navigator.xr.isSessionSupported('immersive-vr')` with clear fallback notice if unavailable).
4. **World Map Modal (`WorldMapModal.tsx`):** Two-column layout: interactive `100×100` SVG blueprint rendering `WORLD_EDGES` (highlighted adjacent links vs. dashed distant links) and clickable `ROOMS` nodes (showing current & visited state), paired with a scrollable room directory list.
5. **Controls Guide Modal (`ControlsModal.tsx`):** Clean two-section reference table for Quest VR controls and Desktop controls.
6. **Desktop Transition Curtain:** Full-screen dark opacity transition (`duration-300`) displaying target room/sub-realm title and subtitle during swaps (in VR, `vr-fader` handles transitions natively).

---

## 14. Global `window` CustomEvent Bus Contract

Decouples React shell, A-Frame components, NPC simulation, and chamber systems cleanly:

| Event Name | Direction | Payload (`detail`) | Behavior |
| :--- | :--- | :--- | :--- |
| `world-navigate` | 3D Portal / Menu → `App` | `{ target: RoomId, from?: RoomId }` | Swaps `#roomContent` in-session & pushes history URL |
| `world-subrealm-switch` | 3D Portal / Terminal → `App` | `{ target: SubRealmId, from?: SubRealmId }` | Swaps active dynamic chamber sub-realm in-session |
| `world-vr-fade` | `App` / Teleport → `vr-fader` | `{ opacity: number, speed?: number }` | Smoothly fades 3D in-headset sphere |
| `world-teleport` | Floor / Pad / Menu → `quest-teleport` | `{ x: number, z: number, pad?: any, allowSnap?: boolean }` | Executes comfort-blink teleport (+ optional snap/seat) |
| `world-floor-hover` | `teleport-floor` → `quest-teleport` | `{ visible: boolean, x?: number, z?: number }` | Updates desktop floor reticle & magnetic lock preview |
| `world-pad-hover` | `teleport-pad` → `quest-teleport` | `{ visible: boolean, pad: any }` | Locks reticle directly onto hovered pad |
| `world-player-teleported` | `quest-teleport` → listeners | `{ roomId: RoomId, x: number, z: number }` | Announces completed player teleport |
| `world-door-too-far` | `room-portal` → `App` | `{ targetTitle: string }` | Shows desktop proximity notice |
| `world-notice` | Any → `App` | `{ message: string }` | Shows 4-second desktop toast notification |
| `world-toggle-context-menu` | Quest `B`/`Y` / Key `C` / Right-Click / Dock → `context-command-menu` | *(none)* | Opens or closes 3D spatial context menu |
| `world-open-npc-dialogue` | Context Menu → `npc-sprite` | `{ profileId: string }` | Opens branching 3D dialogue on target NPC |
| `world-dialogue-opened` | `npc-sprite` → others & Context Menu | `{ id: string }` | Enforces single open dialogue & closes context menu |
| `world-npc-command` | Context Menu → `npc-sprite` | `{ profileId: string, action: 'follow' \| 'wait' \| 'schedule' \| 'status' }` | Applies order to NPC & persists state |
| `world-agent-chatter` | `agentSim` → `npc-sprite` | `{ speakerId: string, partnerId: string, text: string, durationSec: number }` | Displays NPC-to-NPC conversation bubble in loaded room |
| `world-summon-arch` | Context Menu → `arch-controller` | `{ moveInFront?: boolean }` | Materializes Control Arch in front of player & resets 22s timer |
| `world-dismiss-arch` | Arch Button / Context Menu → `arch-controller` | *(none)* | Dematerializes Control Arch immediately |

---

## 15. Blueprint Checklist: Building a New World in a Different Setting

To create a completely new setting (e.g., Grand Museum, Medieval Citadel, Underwater Research Base, Resort Island, Cyberpunk Arcology) on top of this engine:

1. **Define the World Graph (`src/world/rooms.ts`):**
   - Replace `RoomId`, `ROOMS`, `ROOM_ORDER`, `WORLD_EDGES`, `SubRealmId`, and `SUB_REALMS`.
   - Set per-room `bounds`, `obstacles`, `spawnFrom` doorway coordinates, and `mapPos` (`0..100`) for the SVG map.
   - Implement analytical `getRoomFloorHeight` and `isPointInWater` for any contoured outdoor/water rooms.
2. **Create HTML Entry Pages & Update `vite.config.ts`:**
   - Add one `<room>.html` per `RoomId` with `<html lang="en" data-room="<roomId>">` and register all entries in `build.rollupOptions.input`.
3. **Author Characters & Branching Dialogues (`src/world/dialogues.ts` & `src/world/agentSim.ts`):**
   - Supply 4-view green-screen or magenta-screen turnaround sheets (`[Front, Right, Back, Left]`) and record verified `viewCrops`.
   - Define `CHARACTER_PROFILES` (`quickLines`, `nodes`, `actionEvent` hooks), `AGENT_SCHEDULES` across rooms, and `PAIR_DIALOGUES` for autonomous social encounters.
4. **Author Procedural Textures & Room Templates (`src/engine/textures.ts`, `src/engine/sceneTemplates.ts`):**
   - Implement setting-appropriate Canvas PBR materials, skyboxes, and room markup builders—reusing `teleport-floor`, `teleport-pad` (including seated spots with `seat: true; useFaceYaw: true`), `room-portal`, `subrealm-portal`, `arch-controller`, and `#dynamicAgentHost` unchanged.
5. **Tune Audio & Context Actions (`src/engine/audio.ts`, `src/engine/components.ts`):**
   - Set per-room drone frequencies and per-sub-realm filtered noise soundscapes.
   - Plug setting-specific room shortcuts into the `else` branch of `context-command-menu.openMenu()` (keeping NPC target commands, Arch commands, and the 3D Agent Locator intact).
6. **Customize 2D Shell Branding (`src/App.tsx`, `src/components/WorldMapModal.tsx`):**
   - Update world title, SVG hull/map silhouette path in `WorldMapModal`, and chamber program bar labels.
