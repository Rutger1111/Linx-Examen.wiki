## Multiplayer System

[Project Repository](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/MultiplayerSystem.cs)

### Hosting

![2025-05-0623-56-52-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f3ce6fc2-04a2-4823-b44a-f38cac784e51)

### Joining

![ezgif com-video-to-gif-converter (2)](https://github.com/user-attachments/assets/8ab61a9a-59ae-4f1e-9daf-9ec481d16a8c)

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

## Inspector Overview

### Scenes

The Scenes section contains references to scenes used for gameplay and UI transitions.

<img src="https://github.com/user-attachments/assets/46b1527d-6dba-4718-90a6-2a88c05ec9e0" width="500" />


### Prefabs

Here we assign prefabs for dynamically spawned lobby buttons and player entries in the UI.

<img src="https://github.com/user-attachments/assets/10ec2d02-8fc7-4214-a32c-f5669c93e298" width="500" />

### UI

UI references include menus for the lobby list, multiplayer setup, player overview, and in-game interface.

<img src="https://github.com/user-attachments/assets/f95302ac-46f8-4750-ad8c-e072932ae5c9" width="500" />

## Code Explanation

### Overview

The MultiplayerSystem script handles lobby creation, lobby listing, player joining, and syncing players across the network. It also manages the scene transition once all players are ready.

### Start()

Initializes Unity services and performs anonymous authentication when the game starts.

<img src="https://github.com/user-attachments/assets/4b0a687c-192f-49e8-a233-3c3d1c3462b8" width="1500" />

### HandleLobbyHeartBeat()

Sends a regular heartbeat to keep the host’s lobby alive. This runs only for the host player and pings the server every 15 seconds.


<img src="https://github.com/user-attachments/assets/26c070ce-1e20-45c4-8984-cbb37d9c22c9" width="1500" />

### CreateLobby()

* Creates a relay allocation for hosting a game.
* Generates a join code for other players to connect.
* Uses that join code to create a lobby via the Lobby Service.
* Starts the host using NetworkManager.
* Updates the UI to transition from lobby setup to game.

<img src="https://github.com/user-attachments/assets/9d2d8d6e-d940-4f5e-ad05-23ba27ecd51f" width="1500" />

### ListLobbies()

* Queries available lobbies from Unity’s Lobby Service.
* Displays each lobby as a clickable button in the UI.

<img src="https://github.com/user-attachments/assets/d30dec03-9b44-47de-871a-ba18ac9cb6a3" width="1500" />

### joinlobby()

* Joins a lobby using the selected lobby’s ID.
* Retrieves the relay join code from the lobby data.
* Connects to the relay server and starts the client.
* Transitions the UI from lobby selection to the in-game lobby screen.

<img src="https://github.com/user-attachments/assets/3717f3e5-417a-4c7e-aec3-38fdf2219432" width="1500" />

### PlayersJoined()

* Refreshes the player list UI.
* Shows a list of all currently connected players by their client ID.

<img src="https://github.com/user-attachments/assets/aa8dbb6b-6617-4d83-b419-58ddbf037653" width="1500" />


### Event Callbacks

* OnEnable() and OnDisable() register and deregister player connection callbacks.
* HandleClientConnected() and HandleClientDisconnected() update the player list UI when clients connect or disconnect.

<img src="https://github.com/user-attachments/assets/3a44b2dc-c0a9-458a-9add-be2a1ffc84c6" width="1500" />

### StartGame()

* If the local player is the host/server, the scene is transitioned to the gameplay scene using Netcode's scene management.

<img src="https://github.com/user-attachments/assets/c156ef10-0069-4683-9220-27c928bb8741" width="1500" />




