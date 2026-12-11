# Game Design Document & Build Prompt: Grandma's Fridge (`阿嬤的冰箱`)

Copy and paste the specification below directly into Neon to generate the playable single-file web prototype (`index.html`).

---

## 1. Build Prompt & Technical Architecture

Build a complete, self-contained, single-file HTML5 3D puzzle-horror browser game (`index.html`) titled **Grandma's Fridge** (`阿嬤的冰箱`) using **Three.js** (via CDN) and the **Web Audio API** for procedural sound synthesis.

* **Zero External Assets:** Generate all textures, food silhouettes, labels, frost patterns, UI icons, and sound effects procedurally via HTML5 `<canvas>` textures and Web Audio oscillators/noise buffers. Do not rely on external image, 3D model, or audio URLs.
* **Bilingual Support (`EN | 繁體中文`):** Provide an instant `EN | 繁體中文` toggle on the title overlay and top corner HUD. Switching languages dynamically updates all UI text, Grandma's popup dialogs, item inspection names, and status prompts.
* **Retro-Taiwanese Domestic Aesthetic (Anti-Generic UI):** Avoid modern SaaS dark mode, generic rounded dashboard cards, or emoji icons. Style the 3D scene around a classic 1980s–90s Taiwanese kitchen (warm tiled wall, fluorescent kitchen light, vintage mint-cream or brushed-steel three-door refrigerator), and style Grandma's incoming commands as tactile, retro desktop/messenger alert windows with crisp borders and draggable title bars.

---

## 2. Visual Identity & Translucent Material System

To make dense 3D digging readable and tactile without muddy photorealistic textures, render every item inside the fridge as a **glossy, frosted, or semi-translucent 3D volume** (`THREE.MeshPhysicalMaterial` / layered translucent meshes) suspended in varied Jenga-like block dimensions:

* **Optical Depth & Silhouette Bleed:** Blocks use semi-transparent shells (`opacity: 0.45–0.78`, `roughness: 0.12–0.45`, `clearcoat: 0.8`) containing a simplified colored inner core mesh. Players can see blurred color bleeds and vague shapes of blocks buried behind the front layer—motivating them to peel open the stack without giving away exact identities from the outside.
* **Three-Compartment Fridge Structure:**
  1. **Top Freezer (`冷凍庫`):** Matte-frosted ice blocks (`roughness: 0.42`, cool cyan-white specular highlights), vacuum-sealed meat slabs, and stiff frost shaders.
  2. **Middle Main Fridge (`冷藏室` — Largest):** High-gloss wet-sheen Tupperware polyhedra (`clearcoat: 1.0`), amber/green glass sauce jars, foil-wrapped bowls, and crinkly semi-translucent red-and-white striped plastic bags (`紅白塑膠袋`).
  3. **Bottom Vegetable Crisper (`蔬果保鮮層`):** Jewel-toned translucent greens, carrot oranges, and earthy browns packed tightly like a 3D puzzle cube—plus Grandma's rule-breaking contraband (frozen goods or jars shoved in when the top freezer ran out of room).

---

## 3. Core Gameplay Loop: "Rubik's + Jenga" Dissection & Avalanches

### Step 1: Compartment Pop-Out & 3D Orbit
* The closed three-door refrigerator sits centered in the kitchen. Clicking any of the three doors swings it open and pops that compartment's entire packed block cluster forward into the center of the viewport as an independent, floating 3D mass.
* Clicking a **Back to Fridge / 關門換層** button (or clicking outside the cluster/doors) smoothly returns the stack into the cabinet so the player can switch compartments at any time.
* **Orbit Control:** Right-click drag (or `WASD` / Arrow keys) rotates the popped-out 3D cluster smoothly on all axes to inspect sides, top, and rear layers.

### Step 2: Dynamic Slice Sliding & Marquee Dissection
Players can dig into the stack using two complementary manipulation modes:
* **Dynamic Slice Shift (Axis-Locked):** Hovering over a horizontal row, vertical column, or depth plane highlights that slice; dragging pulls the entire layer outward along its axis.
* **Auto-Peel Marquee Tool:** Left-click dragging across the cluster draws a 2D selection marquee box. Releasing the mouse immediately pulls all blocks inside the marquee ~18 cm outward toward the camera to expose the interior core behind them.

### Step 3: Rapid Magnetize & Avalanche Physics
* **1.4-Second Shudder-and-Slam:** Displaced slices or marquee chunks do not stay suspended indefinitely. Upon release, displaced blocks immediately begin shuddering with a strained plastic/ice creak and **rapidly magnetize/slam back into the stack after ~1.4 seconds**, forcing the player to react quickly once a gap opens.
* **Vertical Avalanche Settling:** Pulling blocks out from middle or lower layers causes unsupported upper blocks to drop downward into the void with a clattering impact, potentially re-burying exposed items underneath.
* **Line-of-Sight Target Shimmer:** Whenever a block matching *any* currently active Grandma popup enters unobstructed camera line-of-sight (no other block occluding its center), its glossy edges catch a distinct **golden/white rim-light glint**.

### Step 4: Single-Block Maximize & Collection
* **Maximize Inspection:** Left-clicking any exposed block smoothly zooms and maximizes that single block front-and-center while **temporarily pausing stack collapse**. In maximized view, the translucent outer container becomes clearer so the player can clearly identify the exact item inside (e.g., raw pork belly vs. decoy watermelon).
* **Resolve or Dismiss:**
  * If the maximized block matches an active Grandma dialog, clicking **Take Item / 拿取** (or clicking the block again) collects it, triggers a confirmation chime, and **closes that specific popup window**.
  * If it is a decoy (or not currently requested), clicking **Put Back / 放回** (or `Esc` / background click) shrinks it back into its slot and immediately resumes the stack collapse.

---

## 4. Sensory Overload & Unclosable Dialog System

* **30-Second Command Escalation:**
  * At `0:00`, Grandma sends her first request dialog (`1` active window).
  * Every **30 seconds** thereafter, a new command dialog pops onto the screen with a loud notification chime, stacking in staggered positions across the viewport.
* **Draggable-Only Windows:**
  * Each dialog displays Grandma's message, a subtle urgency pulse, and a draggable title bar so the player can shove windows toward the edges of the screen to clear their view.
  * **No Minimize or Close Buttons:** Windows cannot be closed, minimized, or dismissed until their exact target item is retrieved from the fridge.
* **Grandma Misdirection (Rule-Breaking Logic):**
  * Early commands match the stated compartment, while later commands reflect Grandma forgetting where she stuffed things (e.g., telling you to check the top freezer when she actually crammed the item into the bottom vegetable drawer).
* **Win & Fail States:**
  * **Win Condition:** Successfully retrieve all **5 requested items** before the screen is overwhelmed.
  * **Sensory Overload Fail Condition:** If **6 uncompleted dialogs** accumulate on screen simultaneously (or total viewport occlusion exceeds ~75%), a final massive, unmovable fullscreen dialog (`「叫你拿個東西這麼慢，整個冰箱都被你翻爛了！」` / *"Why are you taking so long? You've torn the whole fridge apart!"*) slams over the screen as the open-door alarm blares continuously.

---

## 5. Item Roster & Bilingual Script (`EN | 繁體中文`)

Populate each compartment with a mix of target items and visual decoys (similar colors/shapes in translucent bags and Tupperware):

| Item ID | Target Item (`EN` / `繁中`) | Visual Appearance (Block & Core) | Claimed vs. Actual Compartment | Grandma's Popup Command (`EN` / `繁體中文`) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Pork Belly Slab**<br>*(五花肉)* | Frosted vacuum-sealed rectangular block; pale pink & white striped core. | **Claimed:** Top Freezer<br>**Actual:** Top Freezer *(1 layer deep)* | **EN:** `"Fetch the pork I put in the top freezer."`<br>**繁中：**`「去把上層冷凍庫那塊五花肉拿出來。」` |
| **2** | **Pickled Cucumber Jar**<br>*(脆瓜罐頭)* | Glossy amber-tinted glass cylinder; dark green sliced core. | **Claimed:** Main Fridge<br>**Actual:** Main Fridge *(middle core)* | **EN:** `"Grab the jar of pickled cucumbers from the middle fridge."`<br>**繁中：**`「冷藏室中間那罐脆瓜幫我拿一下。」` |
| **3** | **Frozen Dumplings**<br>*(冷凍水餃)* | White frosted pouch block; bumpy cream-colored dumpling silhouettes inside. | **Claimed:** Top Freezer<br>**Actual:** **Bottom Crisper** *(buried under greens)* | **EN:** `"Get the frozen dumplings from the freezer—they're right on top!"`<br>**繁中：**`「冷凍庫那包水餃拿出來，就在最上面而已！」` |
| **4** | **Old Ginger Root**<br>*(老薑)* | Semi-transparent red-and-white striped plastic bag; knobby tan core. | **Claimed:** Bottom Crisper<br>**Actual:** Main Fridge *(tucked behind Tupperware)* | **EN:** `"Bring me the red plastic bag with ginger in the vegetable drawer."`<br>**繁中：**`「下面蔬果層那袋紅白塑膠袋裝的老薑拿給我。」` |
| **5** | **Herbal Ointment Jar**<br>*(萬用藥膏)* | Small glossy emerald-green jar; tiny cylinder hidden in dense corner. | **Claimed:** Main Fridge<br>**Actual:** **Bottom Crisper** *(rear corner)* | **EN:** `"Find my green ointment jar in the fridge before my knee acts up!"`<br>**繁中：**`「冰箱裡那罐綠色的藥膏快幫我找出來，我膝蓋在痠了！」` |
| **Decoys** | Watermelon chunks, leftover braised tofu, mystery red bags, ice packs, cabbage heads, soy sauce bottles | Matching translucent/frosted shapes in red, green, white, and amber palettes to create false-positive silhouettes. | Distributed across all three compartments | *(When maximized, shows clear label so player knows to put it back.)* |

### Reactive Avalanche Barks (Non-Blocking Toast Subtitles)
When a displaced slice collapses back or triggers an avalanche, briefly flash a shaking subtitle banner without blocking controls:
* **EN 1:** `"Careful! Everything is going to tumble out!"`
* **EN 2:** `"Stop digging around like that—put things back neatly!"`
* **繁體中文 1：** `「小心一點！東西全部要掉出來了！」`
* **繁體中文 2：** `「不要這樣亂翻，東西等一下全部垮下來！」`

---

## 6. Procedural Audio Requirements (Web Audio API)

Synthesize all audio cleanly without external files:
* **Fridge Compressor Drone:** Continuous low-frequency (`55 Hz` + `110 Hz` harmonic) refrigerator hum that subtly swells as more popup dialogs accumulate.
* **Door Seal Pop:** Rubber magnetic gasket *thump-hiss* when opening or closing any of the three compartments.
* **Plastic & Ice Clatter (Avalanche):** Rapid sequence of short, pitch-varied bandpass noise bursts and resonant hollow clicks (`400 Hz`–`1.8 kHz`) scaled to the number of blocks collapsing back into the stack.
* **Popup Notification Chime:** Piercing two-tone retro messenger alert (`A5` → `E6`) whenever a new 30-second Grandma dialog spawns.
* **Escalating Open-Door Alarm:** Classic refrigerator door-ajar beep (`2.4 kHz` square/sine pulse: `嗶—嗶—嗶—`) that begins once 3+ dialogs are active and accelerates in tempo as screen clutter approaches overload.
