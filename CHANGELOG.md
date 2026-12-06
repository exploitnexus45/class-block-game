# Changes

## v0.1

Shared classroom starter: fixed-size world, first-person controls, block building, three materials, crystal collection, pause/respawn, JSON save/load, tests, contracts, Claude rules, and task cards.

## Glocinshmeel io title screen

- `lobby/index.html`: the web game now opens on the Glocinshmeel io title screen (hills, playing dogs, miner dogs in the mine shaft, a bouncy red PLAY ball to catch, then a loading count to 1024!). After loading, the game starts. The page title is now "Glocinshmeel io".
- `title_screen.py`: the same title screen for the Python/Ursina game. Use `TitleScreen(on_loaded=start_the_game)`. Run `python title_screen.py` to see it on its own.

## Nugget Race Islands

- `lobby/index.html`: three new floating islands, each with its own Nugget race track. Open the game menu (E) and pick one:
  - **Easy island**: a little oval, 2 laps, about 10 seconds.
  - **Medium island**: S-bends and half-road hurdles to steer around, 2 laps, about 20 seconds.
  - **Hard island**: skinny sky roads with hairpins, hurdles and gaps to jump, 3 laps, about 45 seconds.
- Each island has a countdown, a lap counter, a target time (beat it for a star and extra golden bones), and you pop back onto the road if you fall off.
- Each island has a **top 10 scoreboard**. When the page runs as a Claude artifact with the `db` capability, it's shared by everybody (collections `isle_easy`, `isle_medium`, `isle_hard`, one document per player id: `{ name, t, at }`). Without it, the scoreboard is kept on that computer.
- Press 4, 5, 6 on an island to switch islands, B to go back to the lobby.

## Big SMP update (oceans, fishing, boats, The End)

- `lobby/index.html`: everything from the live Glocinshmeel io artifact (v76 to v103), merged with Nugget Race Islands above.
- **Oceans** around every wild island: sandy beaches, a seafloor, and an endless sea past the map edge.
- **Fishing** like Minecraft: craft a rod (3 planks + 1 feather), cast into water, and reel in fast when the bobber gets pulled under. You can catch cod, salmon, tropical fish, pufferfish (poisonous!) and a rare golden fish, plus junk and treasure. Raw fish cook in the furnace and sell in the shop.
- **Boats** (5 planks at a crafting table): put one in the water, press F to row, and row off the map edge to sail to the next island.
- **Endermen**: calm until you look them in the eyes. They teleport, hate water, and drop ender pearls. Ender pearls can be thrown to teleport.
- **Eyes of Ender** (ender pearl + blaze powder) fly toward the **stronghold** under Dragon Rock, which has a 12-frame end portal.
- **The End**: an end stone island with obsidian pillars, end crystals and the **Ender Dragon** boss (swoops, fireballs, dragon's breath). Beat it for the dragon egg, coins and XP, then take the exit portal home.
- Also since v76: Sound 2.0, Pigeon Panic, Minecraft-style water and lava, a gift mailbox, a Nether upgrade (biomes, ghasts, piglins, hoglins, magma cubes), Cryzen-style guns with real reloading, a Minecraft-style inventory, and pretend video ads for bonus rewards.
