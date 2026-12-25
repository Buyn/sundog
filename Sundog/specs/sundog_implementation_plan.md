# SunDog: Frozen Legacy — Feature Implementation Plan

## Phase 1: Core Interface Framework & ZoomAction Architecture
* **ZoomAction Paradigm:** Implement the three core UI entities—**Game Spaces** (physical areas where the character or ship moves), **Standalone Screens** (major subsystems or world views), and **Pop-up Windows** (contextual overlays that do not replace the underlying space). Support seamless zooming into nested details (e.g., ship interior → engineering bay → system schematic → individual component) and stepping back without losing context.
* **Unified Pointer Controls:** Implement a two-action pointer model: an **Action** input (press screen buttons, pick up/drag objects, select destinations, or move toward the pointer) and a **Back Up** input (return to the previous menu/option, or open the Character Status Window when at the top level).
* **Real-Time Simulation & System Menus (`MENU-01`, `MENU-02`, `MENU-05`):**
  * `MENU-01`: Title splash screen with game title, credits, and entry to the main menu.
  * `MENU-02`: Main menu supporting New Game, Continue, Load Game, and Settings.
  * `MENU-05`: Save/load state management, including saving from the Character Status Window (via the floppy disc icon / "SAVE GAME") and resuming from the last saved state.

---

## Phase 2: Character Creation, Backstory & Survival Loop
* **Character Creation (`MENU-03`):** Implement character naming, attribute point distribution (covering **Intelligence**, **Dexterity**, **Strength**, **Charisma**, and **Luck**), starting balance, inheritance overview, and creation confirmation.
* **Narrative Hook & Quest Log (`MENU-04`):** Present the opening premise through documents, dialogues, and an interactive task log rather than a single static text wall:
  * **Zed**'s rescue from the glass mines and inheritance of **Brock Dor-Ceed**'s will, scattered **Uniteller** bank codes, and the scarred star freighter **SunDog**.
  * Escort and briefing by the Rithan lawyer **Magram** (of Spinner, Crest, and Tatuatha) regarding the half-million-credit contract with **The Society of the New Faith** to build and populate the **Banville** colony on **Jondd**.
* **Character Status Window & Survival:** Implement the pop-up personal status window featuring:
  * Four condition meters: **Vigor**, **Rest**, **Health**, and **Nourish**.
  * A **Sleep** action (with Back Up to wake), watch, compass, cash counter, trash/discard slot, and game options.
  * Strict **4-item carry limit** (hand/carried slots for personal gear such as a laser pistol, portable force field, food, and medical supplies) with drag-and-drop transfer between pockets, lockers, and ground/shop slots.

---

## Phase 3: The SunDog as a Mobile Base & Engineering
* **Ship Interior & Movement (`SHIP-01`, `SHIP-02`):** Build the physical deck plan of the *SunDog* where the player moves through central corridors to reach interactive stations.
* **Airlock (`SHIP-07`):** Set as the starting point docked at the spaceport in **Drahew** (capital of **Jondd**), handling transitions between the ship interior and the outside spaceport/city.
* **Living Quarters & Storage (`SHIP-06`, `SHIP-05`):** Implement rest areas along with **Ship's Stores** and **Ship's Locker** pop-up windows for storing food, personal equipment, and spare ship parts.
* **Engineering Bays (`SHIP-04`):** Implement six shipboard systems—**Warp Drive**, **Sub-C Engines**, **Guns**, **Tactical**, **Shields**, and **Pilotage**.
  * Each system consists of **4 components**: one **Control Node** (computer interface) and three operational parts.
  * **Repair & Shunting:** Allow players to drag out burnt-out components and install replacements from their pockets. Support using a multipurpose **shunt** as a temporary substitute for any part *except* the Control Node—at the cost of reduced system effectiveness and a high risk of failure during combat.
* **Cargo Pod Bay (`SHIP-08`):** Implement the rear-docked, self-propelled **Cargo Pod** with its **Pod Driver's Station** (entry/exit) and dedicated **Pod Locker** for overland expeditions.

---

## Phase 4: Cities, Buildings & Social Environment
* **City Map & Exploration:** Implement mid-level ZoomAction city views across **over 50 cities** in the Drahew Region, revealing surrounding districts as the player walks or drives.
* **Buildings & Services:** Entering any building with a door opens a ZoomAction interior overlay where patrons come and go:
  * **Shops:** Purchase personal weapons, portable shields, food, medical supplies, and ship spare parts.
  * **Public Teleports:** Paid fast travel between different districts of a city.
  * **Banking (Unitellers):** Automated terminals in every city supporting cash deposits, withdrawals, and **one-way** inter-system transfers (funds can be transferred *to* another star system, but not pulled *from* another system).
* **Bars & NPC Interactions:** Populate bars with moving patrons and a bartender offering food, drinks (overindulging in beer can cause the player to pass out and be robbed), and **Info**. Through the **Info** option and booth meetings, enable buying/selling rare or black-market upgrades (scanners, cloakers, weapon/targeting upgrades, street gear), haggling, and gathering rumors.
* **Street Hazards & Combat:** Implement mugger encounters in cities (especially in lawless systems like **Woremed**). Resolve street fights using personal weapons and portable shields, allowing the winner to loot the loser; reduce mugging frequency as the player progresses and builds a reputation.

---

## Phase 5: Planetary Scale & Overland Expeditions
* **Planetary Map:** Render planetary geography including mountains, seas, plains, and settlements, distinguishing between cities with spaceports and cities without spaceports (where the *SunDog* cannot land directly, such as **Obburg**).
* **Cargo Pod Expeditions:** Allow the player to drive the **Cargo Pod** out of city limits, zooming out to the continental/planetary map to traverse terrain and search for unmapped locations—most notably the hidden colony of **Banville**.

---

## Phase 6: Spaceflight, Navigation & Interstellar Travel
* **Pilotage Cockpit (`SHIP-03`):** Implement takeoff and landing sequences (planet receding below as the sky fades to black) and cockpit instrumentation: **Condition**, **Warp**, **Fuel**, **Guns**, **Shields**, **Hull Damage**, **System Status** (`W E G T S P H`), **Probability of Warp Success**, and the **Computer Auxiliary Display**.
* **The Drahew Region:** Model the **Jebal Imperial Protectorate**'s Drahew Region as **12 star systems** containing **18 inhabited planets** (including the home system with **Jondd** and **Heavy**).
* **Three-Tier Navigation Maps (`MAPS`):**
  1. **3D Star Map Display:** Shows current system (blue box), selected destination (red box), and Z-axis depth via circle size.
  2. **Star System Map:** Displays planets on orbital rings and plus signs (`+`) marking safe warp points.
  3. **Planetary Map:** Displays cities (white squares) and ship orbital/landed position.
* **Warp Mechanics:** Model gravitational mass interference near planets and stars, requiring sub-light flight to safe warp points, plus time and fuel consumption to charge the warp drives.

---

## Phase 7: Interstellar Economy & Space Combat
* **Trade Exchanges & Warehouses:** Place a Trade Exchange in each city with a live quote ticker and dynamic pricing driven by local supply and demand. Draw purchase funds from the local bank first (then cash on hand), deposit sale proceeds into the local bank, and provide attached **warehouses** to store purchased cargo for later pickup.
* **Tactical Display & Space Combat (`SHIP-03`):** Trigger pirate encounters in space aimed at forcing the player to surrender or jettison cargo. Implement the Tactical Display with:
  * **3D Radar Indicator** (dual top-down and side-view cones).
  * **Shield Level** and **Weapon Charge** management (weapons discharge and must recharge between shots).
  * **Jettison** (dump cargo), **Comm** (incoming ship messages), targeted component damage (including shunt failures), and emergency warp-out capability.

---

## Phase 8: Story Campaign, Cryogens & Endgame
* **Three-Part Contract Progression:** Structure the campaign across **12 progressive missions** fulfilling the inherited contract:
  1. **Find Banville:** Locate the colony on **Jondd**.
  2. **Supply Construction:** Fulfill sequential commodity requests at Banville's exchange by sourcing goods across the Drahew Region.
  3. **Recover Cryogens:** Locate and transport cryogenically frozen colonists (**cryogens**) stored in warehouses scattered across the 12 systems as the colony expands.
* **Late-Game Escalation & Finale:** Increase the difficulty of acquiring later cargo. For the final mission, require the player to track down and install a rare **engine enhancement** and search a **heavily cratered planet** to locate the final destination city. Upon completing all deliveries and bringing Banville to full growth, transfer full ownership of the *SunDog* to the player.
