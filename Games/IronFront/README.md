# Iron Front

Iron Front is an original real-time strategy game developed for PwnRF. Build and defend your base, train infantry, deploy armoured vehicles and fight for control of large scrolling battlefields.

Rather than facing a single opponent, every operation pits you against two independent rival factions that also fight each other. You'll need to manage your resources, protect your supply lines and decide when to attack, defend or take advantage of the fighting elsewhere on the map.

The game runs directly on PwnRF using its Lua scripting API, with original graphics, music and sound effects. No additional hardware, compilation or external dependencies are required.

## Installation

Download the Iron Front ZIP from this repository. You can install the game directly onto your SD card or through PwnRF's built-in IDE.

**Installing using an SD card**

1. Insert your PwnRF microSD card into your computer.
2. Extract the ZIP into the /lua/Games/ directory on the SD card.
3. Safely eject the SD card and return it to PwnRF.

The main game script should be located at:

/lua/Games/IronFront/IronFront.lua

Keep the entire IronFront folder and its contents intact, including the hidden resource folders.

**Installing through the PwnRF IDE**

1. Open PwnRF's self-hosted IDE in your web browser.
2. Navigate to /lua/Games/ in the filesystem panel.
3. Drag and drop the ZIP into the filesystem panel, or select it using the Upload button.
4. Wait for the upload and automatic extraction to complete.

There's no need to extract the ZIP yourself when installing through the IDE. For larger games, copying directly to the SD card may be quicker.

## Launching the game

Navigate to IronFront in PwnRF's Script menu and launch IronFront.lua. Alternatively, open the script in the IDE and run it directly from there.

## Adding Iron Front to your home screen

If you'd like quick access to the game, you can add Iron Front to your home screen as a favourite.

Open the following file, either directly on the SD card or through the IDE:

/lua/.favourites/scripts.txt

Add the full path to the game script on a new line, keeping your existing favourites:

/lua/Games/IronFront/IronFront.lua

Save the file.

To display the Iron Front icon on the home screen, download IronFront.mono from this repository and place it in:

/lua/.favourites/Menu-Icons/

The icon is optional; the game can still be launched without it.

## Operations

There are three operations to choose from:

- **Dustline** – Secure the river crossings and fight for control of the valley.
- **Ridgefall** – Advance through the canyon passes and contest strategically important positions.
- **Breakwater** – Navigate the coastal causeways and battle for control of the coastline.

Each battlefield is contested by three factions. Your forces are shown in blue, while your opponents are identified in red and gold. Gold units also have amber markers above them.

Both opponents collect ore, produce their own reinforcements and engage enemy forces independently. They are just as hostile to one another as they are to you.

To complete an operation, destroy both rival command HQs and vehicle factories. Keep your own command HQ protected, as losing it ends the mission.

You can start any operation from the main menu. Completing one advances you to the next with a fresh base and mission-specific starting forces. Failed operations can be retried. Progress is not saved between game sessions.

## Controls

- **D-pad** – Move the cursor around the battlefield. Moving towards the edges of the screen scrolls the map.
- **Tap A** – Select a friendly unit or building. With units selected, tap A on the ground to move them to that location, or tap A on a visible enemy to attack it.
- **Hold A** – Select nearby combat units.
- **B** – Open the Field Command menu and pause the battle.

### Field Command

Field Command is where you'll manage your base, produce units and issue tactical orders. Use Left and Right to switch between categories, and Up and Down to browse the available options. Press A to confirm or B to go back.

- **Build** – Construct new buildings and expand your base.
- **Infantry** – Train rifle and launcher squads.
- **Vehicles** – Produce combat vehicles and harvesters.
- **Command** – Select units, manage buildings and access the tactical overview.
- **Orders** – Give tactical orders to selected combat units.

The Select all combat units option in the Command category is particularly useful when assembling your army. It includes infantry and vehicles but leaves your harvesters to continue collecting ore.

To leave an operation, select Exit Mission from the Command category and confirm.

## Building your base

To construct a building, select it from the Build category and choose where you'd like to place it on the battlefield. A green outline indicates that the location is suitable, while a red outline indicates that you cannot build there. Press A to confirm construction or B to cancel.

Buildings must be placed on clear terrain within reach of one of your existing structures. You cannot build over units, other buildings or active ore deposits.

As your base grows, you'll need power plants to keep production running, refineries to process ore, barracks to train infantry, vehicle factories to produce armoured units and guard turrets to defend your territory.

Once a unit has been produced, it will emerge from the appropriate building automatically. You can set a rally point by selecting your barracks or vehicle factory and pressing A on the ground where you want newly produced units to assemble.

Damaged buildings can be repaired and unwanted buildings sold through Field Command. Cancelling an active construction or production order refunds 75% of its cost.

## Units

There are several different units to experiment with as you build your army.

- **Rifle squad** – Inexpensive infantry, particularly useful against other soldiers.
- **Launcher squad** – Infantry equipped to engage armoured targets at range.
- **Recon buggy** – Fast reconnaissance vehicle with an extended visibility range.
- **Attack carrier** – A rapid-fire combat vehicle well suited to fighting infantry.
- **Battle tank** – Versatile medium armour for general combat.
- **Missile truck** – Long-range fire support, particularly useful against armour.
- **Heavy assault tank** – Heavily armoured and powerful, but slower than other vehicles.
- **Harvester** – Collects ore and delivers it to your refinery.

Each combat unit has its own speed, weapon range, damage and cost. A balanced army can be more effective than relying on a single type of vehicle.

## Tactical orders

In addition to ordinary move and attack commands, Iron Front allows you to give your units more specific instructions.

Select the units you want to command, press B and open the Orders category. Where an order requires a destination or target, position the gold cursor with the D-pad and press A to confirm, or B to cancel.

- **Guard** – Move to a chosen position and defend it.
- **Area Guard** – Intercept enemies in the surrounding area before returning to the assigned position.
- **Escort** – Follow and protect a friendly mobile unit, such as a harvester.
- **Attack Move** – Advance towards a destination, engaging enemies encountered along the way.
- **Patrol** – Move repeatedly between the starting position and a chosen destination.
- **Stop** – Halt movement and defend the current position.

Units will automatically engage enemies within weapon range, even when stationary. Giving a normal move or attack command replaces the unit's previous tactical order.

## Collecting ore

Ore is your main source of income. Harvesters automatically travel between ore deposits and your refinery, earning up to 100 credits per delivery. These credits can be spent on units, buildings and repairs.

Deposits are finite and do not regenerate during an operation. When a field runs out, harvesters will automatically look for another accessible supply. You can also direct a harvester to a particular deposit by selecting it and pressing A on the ore field.

All three factions compete for the same limited resources. As the game progresses, you'll need to explore the map, secure new deposits and protect your harvesters. Disrupting your opponents' supply lines can be just as valuable as attacking their bases.

## Tactical overview and reconnaissance

The tactical overview, accessible through the Command category, gives you a wider view of the battlefield. Friendly forces appear in blue, visible enemies in red and gold, and ore deposits in green. The ore markers shrink as the deposits are depleted.

Use the D-pad to move around the overview, press A to jump to the selected location or press B to return to the battlefield.

Unexplored areas of the battlefield are hidden by the fog of war. Recon buggies are particularly useful for scouting because they have a larger visibility range than other units. Send them ahead of your army to locate enemy positions, discover new ore deposits and explore unfamiliar territory.

## Built for PwnRF

Iron Front was designed around the capabilities of PwnRF's ESP32 hardware and Lua API.

- Large 1024 × 768 scrolling maps on PwnRF's 320 × 240 display.
- Original RGB565 sprites with eight directional views for mobile units.
- Palette-indexed terrain to make efficient use of PSRAM.
- Collision-aware movement, pathfinding and group formations.
- Animated combat effects and weapon tracers.
- Original PCM music and sound effects with independent audio channels.
- Fully offline gameplay.
- All required assets included with the game.

Iron Front is a single-player game with two AI opponents. Network multiplayer, naval units and persistent campaign saves are not currently included.
