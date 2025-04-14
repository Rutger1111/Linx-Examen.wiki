<h1> 🎮 Cookie construction – Functional Design Document </h1>
<h2> 📝 Game Overview</h2>

<img align="right" width="27%" height="27%" src="https://github.com/user-attachments/assets/4fb76dbf-1327-4393-be7e-7dc0bcb3518b">

**Title:** Cookie construction <br>
**Genre:** Cooperative Puzzle / Physics Simulation <br>
**Players:** 2 (local or online multiplayer) <br>
**Platform:** PC <br>
**Objective:** Work together to construct a gingerbread house using cranes. Be careful—physics apply, and even the smallest bump can ruin the entire structure!

<h2> 🕹️ Core Gameplay Loop</h2>

1. Each player controls their crane to pick up and place building blocks.
1. Players must communicate to avoid collisions or unstable placements.
1. If the house is completed successfully, the level is won.
1. If key pieces fall or the structure collapses, players must retry.

<h2> 🧱 Game Elements</h2>

<img align="right" width="18%" height="18%" src="https://github.com/user-attachments/assets/db2399ce-68e4-42aa-88a3-6eb677d52709">

<h3> 🎮 Player Cranes</h3>

Each player controls a crane with these features:

- **Movement:**

    - WASD for driving
    - when turning only the wheels turn, you can only drive forward and backwards. It works the same as real caterpillar tracks.

- **Crane Arm Control:**

    - Rotate Arm: Left/Right Arrows
    - Raise/Lower Arm: Up/Down Arrows

<img align="right" width="18%" height="18%" src="https://github.com/user-attachments/assets/3bb2a0bf-a747-4ed0-bb8d-c55fc88000ff">

<h3> 🏗️ Building Blocks</h3>

- Types: Walls, Roofs, Chimneys, Windows, Doors
- All pieces are physics-enabled (rigid bodies)
- Shapes and sizes vary (adding difficulty)
- blueprint outline helps guide correct placement
- Snapping system snaps the building blocks to other building blocks that are already standing and to the ground

<h3> 🧲 Crane Magnet</h3> 

- Can only lift one piece at a time
- Magnet attaches to designated magnetable points on blocks
- Manual release: E

<h2> 📐 Blueprint System</h2>

<img align="right" width="10%" height="10%" src="https://github.com/user-attachments/assets/6c2c387f-89e4-40ea-b5c4-a3f676605968">

- Transparent overlay shows the correct final structure.
- Blocks must be placed close enough (within a tolerance) to the outlined position.
- Feedback: Glow or sound when a block is placed correctly or wrong

<h2> ⚙️ Game Mechanics</h2>

<h3> 🧩 Physics</h3>

- Unity Physics Engine (e.g., Rigidbody, Colliders)
- All blocks respond to gravity and collisions
- Bumps or misalignments can cause collapses
- Collision detection between crane and blocks

<h3> 🔄 Retry / Reset</h3>

- 3 lives everytime something falls you lose 1 live
- 3 chances and everytime something falls the humans get slightly more awake. (als er genoeg tijd is)

<h2> 📊 UI / HUD</h2>

- made of cookies
- UI text is frosting
- crunch sounds if clicked
- Blueprint overlay (toggle on/off)
- Crane controls hint (on screen)
- Restart / Quit / play buttons

<h2> 🎨 Art & Sound (work in progress)</h2>

- Gingerbread-themed blocks (candy canes, icing, chocolate roofs)
- Stylized cranes (gingerbread + candy themed)
- Jolly, festive background music
- Comical crash and success sounds


<h1 align="center">old game</h1>

# Pirate bait
<img align="right" width="25%" height="25%" src="https://github.com/user-attachments/assets/4c1d0b92-72c1-4c05-95be-8cd577d9faa8">

<P>Pirate bait, a game about two pirates that are fishing with their lives. <br> It is a  two player game about fishing, in the game you have communicate with each other in order to catch your fish. </P> 
<P> Player 1 has to navigate the bait up and down in order to get closer to a fish or it's habitat. <br> Player 2 can navigate left and right to get closer to the fish. In order to catch the fish, the two players have to navigate close enough to the fish and catch it!</P>
<P>After catching the fish with your hands, you get a mini-game as a skill-check. Again, you have to help each other to win/survive the minigame. Failing the mini-game causes to to lose your fish, so do your best and catch it together. <br> But succeed, and you get rewarded with your fish.</P>
<P>After Catching that juicy fish, you have to bring it back to the surface. Or attach the fish to a torpedo to stay in the water and collect more.<br><br> After the game you can sell all of your fish and buy new upgrades for better exploration and catching experience.</p>

## Game loop
- Players gather in the lobby.
- When the game is started they find themselves on the ocean with the lobby owners gear.
- The game will take 5 minutes.
- After each game the collected fish will be sold.
- After each game you can upgrade your gear
## Fisher
<img align="right" width="15%" height="15%" src="https://github.com/user-attachments/assets/548cf68b-be80-4b36-98e0-56d37da79bd3">

<P>Player 1 stands on the boat and controls the up and down movement.<br> Player 1 also has a radar to fish that player 2 doesn't see</P>

### Fishing line
- The fishing line can go a certain dept.
- The fishing line's decent will slow the the deeper it goes.
- The fishing line can be upgraded in order to go deeper.
- The fishing line's max length is 332 meters long.
### Birds (extra)
- Sea birds periodically come to distract player 1.
- Player 1 has to shoo them away.

## Fishes
<img align="right" width="35%" height="35%" src="https://github.com/user-attachments/assets/86efa886-67dd-4b8d-8825-c425efccc99e">

### Types
- Predator: a fish that can hunt the player. 
- Scavenger: a fish that gets attracted by dead bait.
- Prey: normal fish that sometimes goes to the player. 
### Fish behaviour 
- All fish types avoid the bait
- If any fish type gets close to player, it has a chance to bite. 
- If any fish type  gets caught by the player, the player has to fulfill a DDR skillcheck, if the player fails the fish will be released.
### Predator hunt
- If the predator is close enough, it has a chance to hunt the player.  
- During the hunt, the predator fish will move towards the player.
- If the predator touches the player, the player "dies".

## Bait
<img align="right" width="22%" height="22%" src="https://github.com/user-attachments/assets/875249e3-8a41-4238-b3e8-74a23d993d29">
<P>Player 2 is in the water, can move Left and right and only Player 2 can catch fishes.</P>

### Bait death
<P>
If the player has died during a predator hunt, a cut scene will happen that fishers pulls up an empty rope. "probably dreaming it"
After the cut scene, the player will be dropped on boat and the game continues. 
</P>

### Dangers
- Player 2 to can be Killed by a predator fish.
- Player 2 has oxygen bar, if the bar is empty the player dies
## Islands
### Map
- You can open a map via the main menu.
- When opened, you can choose where to go to. you can choose between a shop, the game or the lobby.
### Shop
### Lobby
### Game
## DDR minigame
- When you catch a fish, you get a DDR mini game skill check. if you fail, you lose the fish.
## Fish index
<img align="right" width="23%" height="23%" src="https://github.com/user-attachments/assets/3592dddb-43e8-4978-ae34-da6640bb97b6">

- fish swim in an aquarium on your choosing screen.
- When clicked on aquarium, you go to the fish index.
- in the fish index you can find the fishes that have been found
- you can see all the info about the fishes

## Upgrades
<img align="right" width="45%" height="45%" src="https://github.com/user-attachments/assets/ef57db23-839a-4cd1-9803-9591689e01b4">

### Oxygen tank
- Oxygen tank so that you drown slower
### Flash light
- flashlight gives more sight, so that you can see farther and more fish
- see [concept art](https://github.com/Rutger1111/Linx-Examen/wiki/Functional-Design#flash-light-1)
### Fish torpedo's
- Can buy torpedo's in the shop
- When used the torpedo counter goes down
- When you catch a fish, an option will appear for torpedo
- When attached to fish, fish will go to the boat.
- Torpedo's can be attached to any fish
- Should be made as funny as possible
# Art concept
## Animations
### Fishers animations
#### hangler
- struggling pulling fish hangler
- pulling fish hangler
- Loosing hangler
- idle fish hangler
#### dwarf
- swimming slow
- swimming fast
- fish strangling
- idle
## Fish
### Fish design
#### Designs
<img width="30%" height="45%" src="https://github.com/user-attachments/assets/d049d193-a176-4872-b3c7-2069ebfc6706">
<img width="30%" height="20%" src="https://github.com/user-attachments/assets/6a62e5fe-0115-46c5-8c1a-dddfe2afd624">
<img width="30%" height="20%" src="https://github.com/user-attachments/assets/23f46aa8-fc6c-4217-a8f1-17d5e354ca17">

#### Choice
We had three style designs made for the fishes, we chose the first design (see above).
The Reason
## Upgrades
### Flash light
<img src = "https://github.com/user-attachments/assets/8571fe8a-57f1-403c-8b84-02abefdef15c" width = "45%" height = "45%">
<img src = "https://github.com/user-attachments/assets/c85e02dd-26e4-459b-b720-0e718086d6ba" width = "45%" height = "45%">

## Fish index
<img src = "https://github.com/user-attachments/assets/d3849033-d3c3-4238-8c92-3dc7ff356b86" width = "45%" height = "45%">

## StyleBoard
<img src = "https://github.com/user-attachments/assets/df0c0fc4-4b2a-4657-92a7-30ed77efae09" width = "90%" height = "90%">


## MoodBoards 
### Character design
<img src = "https://github.com/user-attachments/assets/ac07de4d-64df-45f8-8e49-074142f30905" width = "45%" height = "45%">
<img src = "https://github.com/user-attachments/assets/22b1179f-aedc-4bef-bc8c-fbbf3e670ecb" width = "45%" height = "45%">


### BackGround moodboard
<img src = "https://github.com/user-attachments/assets/eb7cc5cc-fe8a-4e9b-8146-480b1eac141d" width = "90%" height = "90%">
