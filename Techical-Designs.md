# Third Person Camera

[Technical Design Doc For Third-Person-Camera-System](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Third-Person-Camera-System)

# Player Spawning

[Technical Design Doc For Player Spawning](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Player-Spawning)

# PickUp System

[Technical Design Doc For PickUp System](https://github.com/Rutger1111/Linx-Examen/wiki/Z_PickUp-System)

# Multiplayer

[Technical Design Doc For Multiplayer System](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Multiplayer-System)

## Design

<img width="90%" height="90%" src="https://github.com/user-attachments/assets/f48e2688-7863-46c5-aaf3-f66dae7bc71f">

## Research

We researched several multiplayer solutions, like Photon Multiplayer, FishNet, Mirror, and Netcode for GameObjects combined with Unity Multiplayer Services. After creating basic prototypes with each option, we decided to use Netcode for GameObjects. Based on our testing, it runs smoothly and is compatible with most Wi-Fi networks, making it the most reliable solution for our needs.

## Why this way

We chose this approach to make use of Unity’s free multiplayer services. Additionally, we looked for a solution that would work with our school’s Wi-Fi, allowing us to run the game without using mobile data. This way, others can play the game anytime without connectivity issues.

### Multiplayer Script

#### Start()
Initializes Unity services and performs anonymous authentication when the game starts.

#### HandleLobbyHeartBeat()
Sends a regular heartbeat to keep the host’s lobby alive. This runs only for the host player and pings the server every 15 seconds.

#### CreateLobby()
- Creates a relay allocation for hosting a game.
- Generates a join code for other players to connect.
- Uses that join code to create a lobby via the Lobby Service.
- Starts the host using NetworkManager.
- Updates the UI to transition from lobby setup to game.

#### ListLobbies()
- Queries available lobbies from Unity’s Lobby Service.
- Displays each lobby as a clickable button in the UI.

#### joinlobby()
- Joins a lobby using the selected lobby’s ID.
- Retrieves the relay join code from the lobby data.
- Connects to the relay server and starts the client.
- Transitions the UI from lobby selection to the in-game lobby screen.

#### PlayersJoined()
- Refreshes the player list UI.
- Shows a list of all currently connected players by their client ID.

#### Event Callbacks
- OnEnable() and OnDisable() register and deregister player connection callbacks.
- HandleClientConnected() and HandleClientDisconnected() update the player list UI when clients connect or disconnect.

#### StartGame()
- If the local player is the host/server, the scene is transitioned to the gameplay scene using Netcode's scene management.


# Dialogue System

[Technical Design Doc For Dialogue System](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Dialogue-System)

# Fish Spawner

[Technical Design Doc For Fish Spawner](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Fish-Spawning-Manager)

# MiniGame Menu

[Technical Design Doc For MiniGame Menu](https://github.com/Rutger1111/Linx-Examen/wiki/Z_MiniGame-Menu)

# Camera Follow

[Technical Design Doc For Camera Follow](https://github.com/Rutger1111/Linx-Examen/wiki/Z_Camera-Follow-2D)

# Fishes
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
