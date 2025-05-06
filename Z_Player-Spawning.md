## player spawner

[Project Repository](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/SpawnManager.cs)

This code is responsible for handling the spawning and despawning of players in a multiplayer environment. The player spawn system is designed to ensure that players are spawned in designated positions when they enter the game, even across scene transitions. It also supports multiplayer scenarios by ensuring each player spawns based on the number of players in the lobby.

## Code Breakdown

### Awake()

**Purpose**: The Awake method ensures that the SpawnManager object is not destroyed when a new scene is loaded. This is important in multiplayer setups where you need the SpawnManager to persist between scene transitions.

**Functionality**: DontDestroyOnLoad(gameObject) ensures that the SpawnManager remains active even when the scene is unloaded, allowing it to handle spawning across multiple scenes.

<img src="https://github.com/user-attachments/assets/6a4fb983-e59c-42ab-bd8b-dbcbc5c04b26" width="1500" />

### Update()

**Purpose:** This method checks if the server is in the "Multiplayer" scene and ensures that players are spawned based on the number of players connected to the lobby.

**Logic:**

* The Update method checks if the server is running and if the current scene is "Multiplayer".
* It then iterates over all connected clients to check if they have already been spawned.
* If a client hasn't been spawned yet, it calls the SpawnPlayer() method to instantiate the player's character.

<img src="https://github.com/user-attachments/assets/75ebd23e-52c3-423b-8bf9-7b3631309b04" width="1500" />

### SpawnPlayer()

**Purpose:** This method handles the spawning of a new player in the game.

**Logic:**

* The method first checks if a valid player prefab (_prefabToSpawn) is assigned. If not, it logs an error.
* It then instantiates the player prefab at position (0, 0, 0) (this can be adjusted to spawn at different positions).
* The NetworkObject component of the player prefab is used to manage the network identity of the player.
* The SpawnWithOwnership(clientId) function ensures that the player is spawned with the correct ownership (i.e., the player owns their own character).
* After spawning the player, the player is added to the _playerSpawned list and the player's ClientId is set.

<img src="https://github.com/user-attachments/assets/639017f3-b8ed-4868-9eb7-f43e347cf303" width="1500" />

### OnNetworkDespawn()

**Purpose:** This method is responsible for cleaning up when a player leaves the lobby or is despawned.

**Logic:**

* The OnNetworkDespawn() method is overridden to handle the cleanup of the player's network object.
* It checks if the current server is responsible for handling the despawn and if the player object is already spawned. If so, it despawns the object to ensure no references are left behind, freeing up resources.

<img src="https://github.com/user-attachments/assets/3f96d048-4d6b-44fa-8a6d-04f2d445079b" width="1500" />