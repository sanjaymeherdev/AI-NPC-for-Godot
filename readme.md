# CG_NPC — AI Powered NPC System for Godot 4
> Conversational AI NPCs with voice, animations, multiplayer sync, and damage system.

---

## Table of Contents
1. [Features](#features)
2. [Files Included](#files-included)
3. [Quick Setup](#quick-setup)
4. [Player Requirements](#player-requirements)
5. [API Keys](#api-keys)
6. [Inspector Reference](#inspector-reference)
7. [Voice Options](#voice-options)
8. [Animation Requirements](#animation-requirements)
9. [Multiplayer vs Solo](#multiplayer-vs-solo)
10. [Common Problems & Solutions](#common-problems--solutions)

---

## Features

### AI Conversation
- Powered by **Groq API** (free, fast, no credit card required for basic use)
- Full conversation history maintained per session
- Customizable NPC personality via Inspector (no code needed)
- Optional game context injection — tell the AI about your game world
- Player name auto-detection — NPC addresses player by their actual in-game name
- Short, natural responses (2–3 sentences, configurable)

### Voice
- **Free option** — Google Translate TTS, no API key, no daily limit, 10 languages
- **Premium option** — ElevenLabs TTS, realistic voices, male/female selection, 6 voice presets
- Animation sync — talking animation plays while NPC speaks, idle returns after
- Emoji auto-stripped from text before speaking

### Behavior
- **Moving NPC** — walks, detects player, stops, faces player, resumes walking after player leaves
- **Static NPC** — stays in place, no movement logic
- Obstacle avoidance with random rotation
- Flee behavior when attacked (if player not nearby)
- Smooth player-facing rotation with lerp

### Damage & Death
- Health system with configurable max HP
- Takes damage from any source via `take_damage(damage, source_id, weapon_type)`
- Ends conversation immediately when attacked
- Flees if attacked and player is not nearby (Moving NPC only)
- Death animation → auto-removes from scene
- Notifies parent NPC manager on death

### Multiplayer
- Full network sync: position, velocity, rotation, health, state flags
- Server-authoritative damage handling
- Client-side interpolation for smooth movement
- Works with any ENET/WebSocket peer setup by the developer
- Toggle between Multiplayer and Solo mode in Inspector — no code change needed

---

## Files Included

| File | Purpose | Type |
|---|---|---|
| `CG_NPC.gd` | Main NPC script | Attach to CharacterBody3D |
| `NPCvoice.gd` | Free TTS — Google Translate | Child Node, assign to voice_manager |
| `ElevenLabsVoice.gd` | Premium TTS — ElevenLabs | Child Node, assign to voice_manager |

---

## Quick Setup

### Step 1 — Scene Structure
Your NPC scene must follow this structure:
```
CharacterBody3D          ← attach CG_NPC.gd here
├── Cr1/
│   └── AnimationPlayer  ← must be at this path (or edit line in script)
├── CollisionShape3D
├── Area3D               ← interaction area, assign in Inspector
│   └── CollisionShape3D
└── NPCVoice (Node)      ← attach NPCvoice.gd OR ElevenLabsVoice.gd
```

### Step 2 — Add to Groups
Select your NPC node and add these groups in the **Node > Groups** panel:
```
npc
npc_conversational
```
> The script also adds these automatically in `_ready()` but adding manually ensures they appear before the first frame.

### Step 3 — Assign Exports in Inspector
1. Set `groq_api_key` (or leave empty and set at runtime)
2. Set `npc_name` — this is what players see and what the AI uses
3. Write `npc_personality` — describe who this NPC is
4. Assign `interaction_area` — drag your Area3D node here
5. Assign `voice_manager` — drag your NPCVoice or ElevenLabsVoice node here
6. Set `game_mode` — Multiplayer or Solo
7. Set `npc_behavior` — Moving or Static

### Step 4 — Interaction Area Collision
Set your Area3D's collision shape radius to how far you want the player to be detected (recommended: 2–3 units).

The script automatically sets:
- **NPC collision layer**: Layer 6
- **NPC collision mask**: Layers 1, 2, 3
- **Interaction area layer**: Layer 10
- **Interaction area mask**: Layer 3 (player layer)

> If your player is on a different collision layer, change `set_collision_mask_value(3, true)` in `_setup_interaction_area()` to match.

---

## Player Requirements

### Required Group
Your player node **must** be in the group:
```
player
```
Add this in the Node > Groups panel on your player CharacterBody3D.

### Required Methods (Optional but Recommended)
The NPC calls these methods on your player node if they exist. Add them to your player script:

```gdscript
# Show a prompt UI when near an NPC
func show_interaction_prompt(text: String):
    # example: $UI/InteractionLabel.text = text
    pass

# Hide the prompt when leaving NPC range
func hide_interaction_prompt():
    # example: $UI/InteractionLabel.text = ""
    pass
```

### Required: Press E to Talk
In your player script, call `start_conversation()` on the nearby NPC when the player presses your interact key:

```gdscript
# In your player _input() or _process()
func _input(event):
    if event.is_action_pressed("interact"):  # your interact action
        var npcs = get_tree().get_nodes_in_group("npc_conversational")
        for npc in npcs:
            # Check if this NPC has the player nearby
            if npc.nearby_player == self and not npc.is_in_conversation:
                npc.start_conversation()
                break
```

### Required: Send Player Message
When the player types a message and submits it, call:

```gdscript
# After player submits text in your chat UI
npc.send_message("your message text here")
```

### Player Name Detection
The NPC tries to find the player's name automatically in this order:

1. Checks for a variable named by `player_name_variable` export (default: `"player_name"`)
2. Checks common variable names: `player_name`, `display_name`, `username`, `nickname`, `char_name`
3. Checks the node at `player_name_node_path` export (if set) for a `.text` property
4. Checks child nodes named: `Name`, `Nickname`, `PlayerName`, `Username`, `NameLabel`
5. Falls back to `player_display_name` export value (default: `"friend"`)

**Easiest setup** — just name your player name variable `player_name`:
```gdscript
# In your player script
var player_name: String = "Hero"
```

The NPC will find it automatically.

---

## API Keys

### Groq API (Required for conversation)
**Cost: Free** — no credit card required for basic usage

1. Go to [https://console.groq.com](https://console.groq.com)
2. Sign up with Google or email
3. Go to **API Keys** in the left sidebar
4. Click **Create API Key**
5. Copy the key (starts with `gsk_...`)
6. Paste into `groq_api_key` in the NPC Inspector

**Free tier limits:** 14,400 requests/day, 6,000 tokens/minute — more than enough for game NPCs.

---

### Google Translate TTS (NPCvoice.gd)
**Cost: Free — No API key needed.**

No setup required. Select language in Inspector and it works immediately.

> Uses Google Translate's unofficial TTS endpoint. Works reliably but is unofficial — if it stops working in a future update, this will be noted in the documentation.

---

### ElevenLabs TTS (ElevenLabsVoice.gd)
**Cost: Free tier available, but see warning below.**

> ⚠️ **IMPORTANT — READ BEFORE USING ELEVENLABS**
>
> ElevenLabs free accounts may be **rate limited or blocked** when called from game clients due to their anti-abuse system detecting automated requests. This is not a bug in the script.
>
> **Recommendation: Only use ElevenLabs if you have a paid subscription (Starter plan or above).**
> Paid accounts have stable API access without blocking.
>
> Free tier: 10,000 characters/month — may work for testing but not reliable for production.
> Starter plan: $5/month — stable, recommended minimum.

**Setup:**
1. Go to [https://elevenlabs.io](https://elevenlabs.io)
2. Sign up and go to your **Profile** (top right)
3. Click **API Keys**
4. Copy your key
5. Paste into `elevenlabs_api_key` in the ElevenLabsVoice node Inspector

---

## Inspector Reference

### CG_NPC.gd

#### AI Settings
| Export | Type | Default | Description |
|---|---|---|---|
| `groq_api_key` | String | `""` | Your Groq API key |
| `ai_provider` | Enum | `Groq` | AI provider (Groq only) |

#### NPC Identity
| Export | Type | Default | Description |
|---|---|---|---|
| `npc_name` | String | `"Sanju"` | NPC display name |
| `npc_personality` | Multiline String | Friendly NPC | Describe the NPC's personality and behavior |

#### Game Context
| Export | Type | Default | Description |
|---|---|---|---|
| `include_game_context` | bool | `true` | Whether to send game context to the AI |
| `game_context` | Multiline String | `""` | Describe your game world, setting, story — AI uses this to stay in context |

#### Voice
| Export | Type | Default | Description |
|---|---|---|---|
| `enable_npc_voice` | bool | `true` | Enable/disable voice |
| `voice_manager` | Node | `null` | Drag your NPCvoice or ElevenLabsVoice node here |

#### Animations
| Export | Type | Default | Description |
|---|---|---|---|
| `anim_walk` | String | `"Walking"` | Walk animation name |
| `anim_run` | String | `"Running"` | Run/flee animation name |
| `anim_idle` | String | `"Idle"` | Idle animation name |
| `anim_talk` | String | `"Talking"` | Talking animation name |
| `anim_death` | String | `"Death"` | Death animation name |

#### Behavior
| Export | Type | Default | Description |
|---|---|---|---|
| `game_mode` | Enum | `Multiplayer` | Multiplayer or Solo |
| `npc_behavior` | Enum | `Moving` | Moving (walks around) or Static (stays in place) |

#### Player Detection
| Export | Type | Default | Description |
|---|---|---|---|
| `player_display_name` | String | `"friend"` | Fallback name if auto-detection fails |
| `player_name_variable` | String | `"player_name"` | Variable name to look for on player node |
| `player_name_node_path` | NodePath | `""` | Path to a Label/LineEdit node holding player name |

#### NPC Settings
| Export | Type | Default | Description |
|---|---|---|---|
| `max_health` | int | `100` | Maximum NPC health |
| `walk_speed` | float | `2.0` | Walking speed |
| `run_speed` | float | `5.0` | Flee/run speed |
| `flee_duration` | float | `3.0` | How long NPC runs before stopping |
| `gravity` | float | `9.8` | Gravity strength |
| `obstacle_raycast` | RayCast3D | `null` | Assign a RayCast3D for obstacle detection |
| `rotation_angle` | float | `45.0` | Degrees to rotate when obstacle detected |
| `interaction_area` | Area3D | `null` | Area3D that detects player proximity |

---

## Voice Options

### Option A — NPCvoice.gd (Free, No Key)
Best for: prototyping, jam games, anyone without API budget.

```
Attach NPCvoice.gd to a child Node
Drag it into voice_manager export on CG_NPC
Select language in Inspector
Done — no key needed
```

| Export | Options | Description |
|---|---|---|
| `enable_voice` | bool | Toggle voice on/off |
| `language` | en, es, fr, de, it, hi, ru, ja, ko, zh | Spoken language |
| `speed` | 0.25 – 2.0 | Speech speed |
| `voice_volume` | 0.0 – 1.0 | Volume level |

### Option B — ElevenLabsVoice.gd (Premium, BYOK)
Best for: shipped games, realistic NPC voices, paid projects.

> ⚠️ Requires paid ElevenLabs subscription for reliable use. See warning in API Keys section.

```
Attach ElevenLabsVoice.gd to a child Node
Paste API key in Inspector
Select gender and voice preset
Drag it into voice_manager export on CG_NPC
```

| Export | Options | Description |
|---|---|---|
| `elevenlabs_api_key` | String | Your ElevenLabs API key |
| `enable_voice` | bool | Toggle voice on/off |
| `voice_gender` | Male, Female | Gender selection |
| `female_voice` | Rachel, Bella, Elli | Female voice preset |
| `male_voice` | Adam, Josh, Antoni | Male voice preset |
| `voice_stability` | 0.0 – 1.0 | Lower = more expressive, Higher = more consistent |
| `voice_similarity_boost` | 0.0 – 1.0 | How closely to match original voice |
| `voice_volume` | 0.0 – 1.0 | Volume level |

---

## Animation Requirements

### If Using the Included Demo Character
All animations are pre-configured. No changes needed.

### If Using Your Own Character
Your AnimationPlayer **must have these 5 animations** with exact names matching your Inspector exports:

| Animation | Default Name | What it plays during |
|---|---|---|
| Walk | `Walking` | NPC moving around |
| Run | `Running` | NPC fleeing after being hit |
| Idle | `Idle` | Standing still, waiting |
| Talk | `Talking` | AI is responding, voice playing |
| Death | `Death` | NPC health reaches 0 |

> ⚠️ **If any animation is missing**, the NPC will fall back to Idle silently. No crash — but the NPC will look wrong. Double check your AnimationPlayer animation names match exactly (case-sensitive).

**To use different names**, just change the export values in the Inspector:
```
anim_walk = "Walk"       # if your animation is called "Walk" not "Walking"
anim_death = "Die"       # if your animation is called "Die" not "Death"
```

### AnimationPlayer Path
By default the script looks for AnimationPlayer at:
```
$Cr1/AnimationPlayer
```
If your character has a different structure, edit this line in `CG_NPC.gd`:
```gdscript
@onready var animation_player: AnimationPlayer = $Cr1/AnimationPlayer
# Change to match your scene, e.g.:
@onready var animation_player: AnimationPlayer = $AnimationPlayer
@onready var animation_player: AnimationPlayer = $Character/AnimationPlayer
```

---

## Multiplayer vs Solo

### Solo Mode
Set `game_mode = Solo` in Inspector.
- No multiplayer peer required
- All logic runs locally
- Good for single player games or testing

### Multiplayer Mode
Set `game_mode = Multiplayer` in Inspector.
- Requires a multiplayer peer to be set up by the developer before the NPC scene loads
- NPC logic is **server-authoritative** — only the server moves the NPC and handles damage
- Clients receive synced position, velocity, rotation, health, and state
- Compatible with any peer: ENET, WebSocket, etc.

**Minimum multiplayer setup by developer:**
```gdscript
# Host (server)
var peer = ENetMultiplayerPeer.new()
peer.create_server(7777, 4)
multiplayer.multiplayer_peer = peer

# Client
var peer = ENetMultiplayerPeer.new()
peer.create_client("127.0.0.1", 7777)
multiplayer.multiplayer_peer = peer
```
Once the peer is set, NPC sync works automatically.

---

## Common Problems & Solutions

### NPC does not detect player
**Cause:** Player is not in the `player` group.
**Fix:** Select your player node → Node tab → Groups → add `player`.

---

### NPC conversation never starts
**Cause 1:** `groq_api_key` is empty.
**Fix:** Add your Groq API key in the Inspector.

**Cause 2:** Player script does not call `npc.start_conversation()`.
**Fix:** Add the interact input check to your player script. See [Player Requirements](#player-requirements).

**Cause 3:** NPC is already in conversation or dead.
**Fix:** Check `npc.is_in_conversation` and `npc.sync_is_dead` before calling.

---

### NPC voice does not play
**Cause 1:** `voice_manager` not assigned.
**Fix:** Drag your NPCVoice or ElevenLabsVoice node into the `voice_manager` export.

**Cause 2:** `enable_npc_voice` is false.
**Fix:** Enable it in Inspector.

**Cause 3 (ElevenLabs):** Free account blocked by ElevenLabs.
**Fix:** Upgrade to a paid ElevenLabs plan (Starter $5/month minimum). Free accounts are not reliable for API calls from game clients.

---

### ElevenLabs returns HTTP 401 or 403
**Cause:** API key is wrong or account is free tier blocked.
**Fix:** Double check key is copied correctly. If correct, upgrade ElevenLabs account.

---

### NPC walks through walls
**Cause:** `obstacle_raycast` not assigned.
**Fix:** Add a RayCast3D child node pointing forward from the NPC, assign it to the `obstacle_raycast` export. Set ray length to ~1.5 units.

---

### NPC does not face player
**Cause:** NPC is set to Static behavior.
**Fix:** Change `npc_behavior` to `Moving`, or manually call `_face_player()` after player enters range for static NPCs.

---

### Death animation does not play / NPC disappears instantly
**Cause:** Animation name mismatch.
**Fix:** Check your AnimationPlayer has an animation named exactly `Death` (or whatever you set in `anim_death`). Names are case-sensitive.

---

### In multiplayer — NPC moves on clients but damage doesn't apply
**Cause:** Damage is being called on client instead of server.
**Fix:** Always call `take_damage()` from the server or use `rpc_id(1, ...)`. The script handles this internally if called correctly — make sure your weapon/projectile damage calls go through the server.

---

### NPC does not call player by name
**Cause:** Player name variable has a different name.
**Fix:** Set `player_name_variable` export to match your variable name. Example: if your player script has `var display_name = "Hero"`, set `player_name_variable = "display_name"`.

---

### Groq API returns error 429
**Cause:** Rate limit hit (too many requests per minute).
**Fix:** Groq free tier allows 6,000 tokens/minute. In a multiplayer game with many NPCs all calling Groq simultaneously, this can be hit. Consider adding a short cooldown between NPC messages (1–2 seconds minimum, already partially handled by the `is_waiting_for_ai` flag).

---

### NPC spams messages while waiting for AI
**Cause:** Player sends multiple messages before AI responds.
**Fix:** Already handled — `is_waiting_for_ai` blocks new messages while waiting. If bypassing this, do not call `send_message()` before the previous response arrives.

---

## Quick Checklist

Before testing, confirm:

- [ ] Player node is in group `player`
- [ ] NPC node is in group `npc` and `npc_conversational`
- [ ] `groq_api_key` is set in Inspector
- [ ] `interaction_area` is assigned in Inspector
- [ ] `voice_manager` is assigned (if using voice)
- [ ] AnimationPlayer has all 5 animations with matching names
- [ ] Player script calls `show_interaction_prompt()` / `hide_interaction_prompt()`
- [ ] Player script calls `npc.start_conversation()` on interact press
- [ ] Player script calls `npc.send_message(text)` on chat submit
- [ ] `game_mode` matches your project (Solo or Multiplayer)
