## Fish Spawning Manager BreakDown

The Spawning Manager is responsible for spawning enemies (fish) within a 2D vector space. It manages the number of fish that can be spawned per spawn position and ensures they remain within a designated area

![ezgif com-crop](https://github.com/user-attachments/assets/8b2fb94e-27f6-4871-8101-dc0b63f24f55)

## Code Link

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSpawner/FishSpawnerManager.cs)

## Inspector Breakdown

### Spawnpoint

The position where fish spawn within a defined area around the spawn point.

![Screenshot 2025-03-26 142241](https://github.com/user-attachments/assets/2746280e-22be-49ac-9cae-7aec32ad6538)

### enemy prefab

The fish prefab that gets spawned by the spawner.

![Screenshot 2025-03-26 142258](https://github.com/user-attachments/assets/dfe4e068-16d0-4f64-8d07-60e195ac0545)

### spawn erea

Defines the size of the area where fish can spawn around the spawn point.

![Screenshot 2025-03-26 142325](https://github.com/user-attachments/assets/99055ee7-b479-4255-9f81-419a034f6633)

### spawn cool down

A timer that determines how often new fish can spawn.

![Screenshot 2025-03-26 142341](https://github.com/user-attachments/assets/203d1f3e-0339-4a71-a194-aa9f4f6228cc)

### spawn cool down reset

The time at which the spawn cooldown resets, allowing new fish to spawn.

![Screenshot 2025-03-26 142352](https://github.com/user-attachments/assets/29c8a1eb-073d-4fbc-bcb7-2c6b17a53956)

### enemies spawned

A list that keeps track of all currently spawned fish.

![Screenshot 2025-03-26 142406](https://github.com/user-attachments/assets/dfd67efa-65db-4761-919b-44da8511538a)

### max enemies

The maximum number of fish that can be spawned by this spawner. Once a fish is removed (e.g., caught), a new one can spawn if there is room.

![Screenshot 2025-03-26 142416](https://github.com/user-attachments/assets/44647cac-500e-46e1-b8d3-6c470285db23)

### spawnparent

The parent object under which all spawned fish are placed. This keeps the scene hierarchy organized.

![Screenshot 2025-03-26 142427](https://github.com/user-attachments/assets/e76b5bbf-ca90-43fa-91a7-0ebfad5a16e3)

## Code Explanation

### Code Link

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSpawner/FishSpawnerManager.cs)

### SpawnHandle

Handles fish spawning and removal. When a fish is caught, it is removed from the list, allowing a new fish to spawn.

![Screenshot 2025-03-26 150155](https://github.com/user-attachments/assets/046b03f8-f481-43b3-bcac-2aeabb65f008)

### StartSpawnHandle

Spawns all fish at the beginning of the game.

![Screenshot 2025-03-26 150048](https://github.com/user-attachments/assets/5cd050db-79fd-4221-9aab-bb0b98fb2652)


### InitializeSpawning

Manages the spawning process throughout the game.

* Spawns fish at the start.
* Continuously checks the spawn area size before spawning new fish.
* Adds spawned fish to the scene hierarchy under the designated parent.

![Screenshot 2025-03-26 145821](https://github.com/user-attachments/assets/8d4c48ea-f376-4c8d-b036-7ad70ccb2853)

### gizmos

Visualizes the spawn area for each spawn point in the editor.

![Screenshot 2025-03-26 150439](https://github.com/user-attachments/assets/b40f0eb9-1c9c-4fd8-af2b-75fe4e8b7d33)


