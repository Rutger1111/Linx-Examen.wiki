## Developers
Rutger van de laar (Lead Developer)
- Snapping [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/Snapping/Snap.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Snap-Explanation)
- HoverInMiddle[code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/HoverInMiddle/HoverInMiddle.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_HoverInMiddle)
- Fish AI [Code](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Fish-System-Explanation), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Fish-System-Explanation)
  
Renzo Reemer (game Designer)
- Crane movement [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/Movements.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Crane-Controls)
- Rope [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/Crane/RopeBuilder.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_RopeBuilder)

- Reeling [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/PlanB/Hengel/Reeling.cs), [Funcional design](https://github.com/Rutger1111/Linx-Examen/wiki/Functional-Design#fisher), [Technical design](https://github.com/Rutger1111/Linx-Examen/wiki/Techical-Designs#Reeling)
- Movement [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/PlanB/Hengel/MovingHook.cs), [Functional design](https://github.com/Rutger1111/Linx-Examen/wiki/Functional-Design#bait),  [Technical design](https://github.com/Rutger1111/Linx-Examen/wiki/Techical-Designs#swimming)

Ruben Kossen
- Multiplayer  [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/MultiplayerSystem.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Multiplayer-System)
- Third-Person Camera [Code](https://github.com/Rutger1111/Linx-Examen/tree/main/Linx/Assets/_New%20Game/Scripts/Camera), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Third-Person-Camera-System)
- Player Spawner [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/SpawnManager.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Player-Spawning)
- Pick Up [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/PickUp.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_PickUp-System)

- Fish Spawner  [Code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/OldGame/Script/FishSpawnerManager.cs), [Visual sheet](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Fish-Spawning-Manager)
  

# Multiplayer

<table>

<td width="33%" align="left">

- **CreateLobby():** When the "Create Lobby" button is clicked, a lobby is created and the player who creates it becomes the host. If the host leaves, the lobby is automatically destroyed.

</td>

<td width="33%" align="left">

<img align="right" width="100%" height="100%" src="https://github.com/user-attachments/assets/9d2d8d6e-d940-4f5e-ad05-23ba27ecd51f">

</td>

<td width="33%" align="left">

![2025-05-0623-56-52-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f3ce6fc2-04a2-4823-b44a-f38cac784e51)

</td>
</table>
<table>

<td width="33%" align="left">

- **JoinLobby():** JoinLobby allows players to join lobbies that have fewer than two players.

</td>

<td width="33%" align="left">

<img align="right" width="100%" height="100%" src="https://github.com/user-attachments/assets/3717f3e5-417a-4c7e-aec3-38fdf2219432">

</td>

<td width="33%" align="left">

![2025-05-0623-56-52-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/8ab61a9a-59ae-4f1e-9daf-9ec481d16a8c)

</td>
</table>


## Design

<img width="90%" height="90%" src="https://github.com/user-attachments/assets/f48e2688-7863-46c5-aaf3-f66dae7bc71f">

## Research

We researched several multiplayer solutions, like Photon Multiplayer, FishNet, Mirror, and Netcode for GameObjects combined with Unity Multiplayer Services. After creating basic prototypes with each option, we decided to use Netcode for GameObjects. Based on our testing, it runs smoothly and is compatible with most Wi-Fi networks, making it the most reliable solution for our needs.

## Why this way

We chose this approach to make use of Unity’s free multiplayer services. Additionally, we looked for a solution that would work with our school’s Wi-Fi, allowing us to run the game without using mobile data. This way, others can play the game anytime without connectivity issues.

## External tools

For the multiplayer functionality, we use Unity Multiplayer Cloud Services, which include:

* NetCode For GameObjects
* Unity Lobby
* Unity Relay

## Multiplayer Script

The player should be given two options: Host a Lobby or Join a Game.

**Hosting a Lobby:**
When a player chooses to host, a lobby is created using Unity Lobby, and a join code is generated. This join code can be shared with another player to 
allow them to join. The host has two controls:

* Start Game – to begin the game when both players are present.

* Destroy Lobby – to close the lobby manually.

**Joining a Game:**

When a player selects this option, they can enter the host’s join code to connect. Unity Relay is used to handle the actual network connection between the players once the game starts.

**Lobby Management:**

The system checks the number of players in the lobby every second to determine if both players are present (maximum of 2 players per lobby).

A heartbeat is sent periodically to keep the lobby alive. Unity Lobby requires a heartbeat at least once every 10 seconds; otherwise, the lobby will no longer be visible to other players.

**Host leaving**

If the host leaves the lobby, the lobby is destroyed and the client is removed automatically.

### Hosting

![2025-05-0623-56-52-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f3ce6fc2-04a2-4823-b44a-f38cac784e51)

### Joining

![ezgif com-video-to-gif-converter (2)](https://github.com/user-attachments/assets/8ab61a9a-59ae-4f1e-9daf-9ec481d16a8c)

### Start()

* Initializes Unity Services + Anonymous Auth

### HandleLobbyHeartBeat()

* Keeps lobby alive every 15 seconds (host-only)

### CreateLobby()

* Create Relay allocation

* Generate join code

* Create lobby via LobbyService

* Start Host

* Update UI

### ListLobbies()

* Query LobbyService

* Display lobbies as buttons

### JoinLobby()

* Use lobby ID to retrieve join code

* Join via Relay

* Start Client

* Transition UI

### PlayersJoined()

* Refresh lobby UI player list

* Uses connected client IDs

### StartGame()

* Host transitions all players to gameplay scene

* Uses Netcode's scene management


## Third Person Camera

<table>

<td width="33%" align="left">

- **RotationFollow():** 

* Calculates a rotated position around the player.
* Adjusts camera position based on rotation, distance, and offset.
* Always looks at the player.

</td>

<td width="33%" align="left">

<img align="right" width="100%" height="100%" src="https://github.com/user-attachments/assets/31a1be0e-9b42-4e87-9432-a15f543be811">

</td>

<td width="33%" align="left">

![2025-05-2210-05-14-ezgif com-video-to-gif-converter (4)](https://github.com/user-attachments/assets/da63d91c-b701-4658-bc17-17542b3d3c0f)


</td>
</table>


# Fish system
the fish system is responsible for making the fish alive, it uses inheritence to easily make a new fish and make it to your liking using new commands or states.
## Design
<img width="90%" height="90%" src="https://github.com/user-attachments/assets/00d039b5-c077-4f0c-a870-a9695f9570ae">

### Fish scripts
- Every  fish script is for a different kind of script and inherits the Fish abstract class.
- Every  fish has its own swimming area (height, low), speed and states.
- Every fish checks its state every second
- Every Fish inherits the Base Fish script in order to make it easily editable and have standard variables
- Every Fish calls the base.Update in its invoke to put the basic update from the Fish class in one place.
#### Why state check every second
- The fish calls it every second so that we dont have to make it difficult with the chance
- for example, we dont want the fish to switch states every frame. that would be very messy
### Commands
- Every Command inherits ICommand Which is an abstract class, in order to make The commands draggable in the editor and make it easy to invoke it.
## EStates
- EStates has all the states a fish can be in.
## Fish
- Fish is an abstract class that is inherited by every fish script such as FPrey.
- In the update it calls the CheckState function every second.
- In the CheckState function it rolls to check what state the fish has to be in following the current circumstances.

- In the Update is a switch case that checks what state a fish is in and calls the right command
## FPrey
- FPrey is the script for the prey fish.
- FPrey only uses base.Update() in the Invoke(), base.Update() calls the update from the Fish class
## Commands
### Roaming
- In the roaming's Invoke function, is a check whether the fish has allready a waypoint, if it does not it gets a new one. Otherwise it calls the MoveToWaypoint function.
- In ChooseWaypoint function it gets a new waypoint depending on the fishe's settings.
- In MoveToWaypoint function it moves to the waypoint and gets the right rotation so it doesn't swim upside down.
### Allured
- In MoveToBait function it moves to the Bait's position and gets the right rotation so it doesn't swim upside down.
## InitializeSpawning

<table>

<td width="33%" align="left">

**InitializeSpawning():** Manages the spawning process throughout the game.

* Spawns fish at the start.
* Continuously checks the spawn area size before spawning new fish.
* Adds spawned fish to the scene hierarchy under the designated parent.

</td>

<td width="33%" align="left">

<img align="right" width="100%" height="100%" src="https://github.com/user-attachments/assets/8d4c48ea-f376-4c8d-b036-7ad70ccb2853">

</td>

<td width="33%" align="left">

![2025-05-0623-56-52-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/8b2fb94e-27f6-4871-8101-dc0b63f24f55)

</td>
</table>

# Reeling
<img width="90%" height="90%" src="https://github.com/user-attachments/assets/8f4125b6-c907-467e-8611-f6a68f00d2a4">

- the fishing line has a certain maximum length and is not able to move further.
- if you press W the hook will move towards the fishing rod.
- the closer you get to the maximum line length the slower you move.
# Bait
## swimming
<img width="90%" height="90%" src="https://github.com/user-attachments/assets/7a217ec4-f84d-459f-8faa-ec97a66244dd">

- use a/d to move to the side's

# Mini Games
## SliderGame
<img width="90%" height="90%" src="https://github.com/user-attachments/assets/09e3e2ec-9a31-4a5f-9e28-09ff449ad833">

press "space" at the right moment to land the ball inside the green 
