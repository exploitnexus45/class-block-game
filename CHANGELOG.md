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

## Backpack fix, hard strongholds, ninja katana, detailed blocky characters, poop blocks, new looks

- `lobby/index.html`:
  - **Backpack fix**: stacks past the first 36 slots no longer duplicate, and only keepable items go in the hotbar.
  - **Hard strongholds**: a twisty maze with 9 rooms (library, prison with an iron-bar cage, loot chests), silverfish, infested stone bricks and a silverfish spawner.
  - **Ninja katana**: right-click to draw it over your shoulder, left-click to slash.
  - **Detailed blocky characters**: players, animals and monsters get pixel-skin shading, outlines and lots of small 3D parts (pockets, laces, stitching, flies on zombies), plus breathing, head turns and hit squash.
  - **Poop block 💩**: swirly brown block with corn bits. Anything walking on it slows down and goes PFFFT. Craft 4 from 3 dirt + 1 wheat, or pick it from the new "Fun & fancy" palette in build mode.
  - **New looks** in the Nugget shop: Master chef (spatula + frying pan, right-click flips the egg), Baseball star and Royal knight (plate armor, plume, cape, longsword, right-click to block with the shield).
  - **Baseball star**: black + gold uniform, batting helmet, gold chain, 20% bigger, a glossy mahogany bat. Right-click for a batting stance (bat waggle + leg tap), left-click for a pro swing (stride + hip turn). Press **Y** to toss a ball up and smack it (CRACK + sparks), **U** to flip the bat and catch it. Works in the lobby too (when you're not riding Nugget). Nugget keeps **T** (trick) and **X** (Super Bark).
  - **Master chef tricks**: the pan sizzles with steam, right-click for a FIRE flare + egg flip, **Y** flips a pancake way up and catches it, **U** juggles three chef knives.
  - **Royal knight glow-up**: shinier armor with gold rivets and trim, a 5-piece royal cape that flows back when you run, a ruby sword, a bigger plume, and **U** for a sword spin + salute.
  - **Heads + chins**: heads nod from the neck and tilt about half as far, so faces don't sink into collars looking down or show a giant chin looking up. The Chef, Baseball star and Classic kid got a round chin with a dimple.
  - **Upgraded mobs**: piglins, hoglins, blazes, ghasts and the Ender Dragon are much more detailed.

## Character glow-up: realistic style option, blocky crew 2.0, ninja + knight upgrades, Classic kid POWER UP

- `lobby/index.html`:
  - **Character style**: blocky is the default again. A realistic human style (beefier bodies, connected neck/shoulders/hips, real noses, faces that blink, talk and react) can be switched on in the Nugget shop.
  - **Blocky crew 2.0**: softer shading, very slightly rounded edges, faces that blink, squint when hurt, grin when happy and move their mouths when talking. Legs swing from the hip and bend at the knee when walking.
  - **Shadow ninja**: armored navy gi, chest plate, shoulder guard, forearm guards, a flowing scarf, two crossed katanas on the back, eyes that glow red when the blade is out. **Y** throws a shuriken that sticks in blocks and lodges in mobs (no damage).
  - **Royal knight**: gold + silver armor, horned helmet, huge spiky shoulder armor, glowing visor eyes, a glowing cape emblem and a flaming sword.
  - **Classic kid POWER UP** (just for looks): **Y** starts with two cute little hops... then lightning and energy get sucked in, spiky glowing hair, an anime energy aura, speed lines and a building 犬最強!!! ("dogs are the strongest") shout, a pillar of fire, a giant shockwave and a burning patch left behind. **U** switches the power color (fire, gold, blue, red + black).
  - **Daily reward**: the streak pop-up now has a "No thanks (skip)" button (Esc works too), so you never have to watch the ad. Skipping gives no bones, but your streak still counts.
  - **Real-life style ads**: the reward ads are now animated 15-second commercials drawn on a canvas, with characters that walk, talk, jump and react, an announcer voice and subtitles. There are 6 made-up products: Nugget's Crunchy Bones, Squeaky Ball 3000, Bark Cola, Pupcorn, Grandma's Sock Soup and the Infinite Homework Eraser. Some use cartoon people and dogs, some use the blocky crew and Nugget.
  - **Nugget tricks**: T now picks from 8 tricks. New ones: play dead, roll over, high five and dance party.
  - **Moves card**: picking a look pops up its special keys (plus Nugget's lobby keys) for 7 seconds, and **H** shows or hides it anytime. Ghost Nugget on/off moved from H to **G**.
  - **New game mode: Floor is Lava** (the fiery gate across from the snow arch). The lava rises faster and faster while you climb the platforms spiralling around your tower, cross the bridge of hops to the golden crown in the middle, and try to be the last one standing. Friends in the game share one round (the player who has been there longest runs the clock and the bots), and bots fill the empty towers. If you melt you become a ghost and can fly around and watch.
  - **Floor is Lava: crumbling platforms**. About 1 in 4 platforms is gray and cracked. Land on one and it crumbles about a second later, then comes back after 4 seconds. Bots hurry off them, wait for them to come back, and sometimes fall. Friends in the same round see the same crumbles.
  - **Floor is Lava 2.0**:
    - 3 maps that rotate each round: The Towers, The Volcano (a giant stepped volcano you climb with little steps) and Skyscraper City.
    - Lava waves: a warning, then the lava surges up for a few seconds and goes back down.
    - Fireballs: the lava bubbles, then shoots a fireball across the platforms that knocks you back. The schedule comes from the round seed, so everyone sees the same ones.
    - Smarter bots: they race the real players, wait for fireballs to pass, skip a hop when they can, and trash talk (friendly) in the chat.
  - **Floor is Lava ghost powers**: when you melt, you become a ghost with 4 powers that can change who wins (keys 1-4, or the on-screen buttons): 🔥 Fireball (knocks players back), 💨 Gust (blows away everyone near a spot), 💥 Crumble (makes a platform fall, it comes back later) and 🧱 Ghost Block (a block that lasts 6 seconds, to help or to block someone). Each power has a recharge time. Melted bots come back as ghosts and go after the leader. Ghost powers sync with other players and hit bots too.
