## Spawning Manager explanation

spawner spawns enemys, fish in this game on a 2D vector manages how many fish can spawn per spawn position 

gif here of gameplay from spawner

## Code link

link to code under

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSpawner/FishSpawnerManager.cs)

## inspector explanation

explanations what every part does what all the objects in the inspector does

### Spawnpoint

spawnpoint is the postion where to spawn the fish in the erea around the spawnpoint 

![Screenshot 2025-03-26 142241](https://github.com/user-attachments/assets/2746280e-22be-49ac-9cae-7aec32ad6538)

### enemy prefab

fish prefab to spawn

![Screenshot 2025-03-26 142258](https://github.com/user-attachments/assets/dfe4e068-16d0-4f64-8d07-60e195ac0545)

### spawn erea

the size where the fish can spawn around the spawnpoint

![Screenshot 2025-03-26 142325](https://github.com/user-attachments/assets/99055ee7-b479-4255-9f81-419a034f6633)

### spawn cool down

timer of when the fishes can spawn agian

![Screenshot 2025-03-26 142341](https://github.com/user-attachments/assets/203d1f3e-0339-4a71-a194-aa9f4f6228cc)

### spawn cool down reset

timer reset time

![Screenshot 2025-03-26 142352](https://github.com/user-attachments/assets/29c8a1eb-073d-4fbc-bcb7-2c6b17a53956)

### enemies spawned

enemies that spawned can be found back in this list

![Screenshot 2025-03-26 142406](https://github.com/user-attachments/assets/dfd67efa-65db-4761-919b-44da8511538a)

### max enemies

max enemies that can be spawned from this spawner if a fish is goate than a new fish can spawn

![Screenshot 2025-03-26 142416](https://github.com/user-attachments/assets/44647cac-500e-46e1-b8d3-6c470285db23)

### spawnparent

parent where the spawned fish should spawn under used to keep the hierarchy clean

![Screenshot 2025-03-26 142427](https://github.com/user-attachments/assets/e76b5bbf-ca90-43fa-91a7-0ebfad5a16e3)

## code explanation

here is expain the code for a small bit link to code under

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSpawner/FishSpawnerManager.cs)

### SpawnHandle

handles the spawning of fish in the game so when you catch a fish they are removed from the list

![Screenshot 2025-03-26 150155](https://github.com/user-attachments/assets/046b03f8-f481-43b3-bcac-2aeabb65f008)

### StartSpawnHandle

spawns all the fish at the start the game

![Screenshot 2025-03-26 150048](https://github.com/user-attachments/assets/5cd050db-79fd-4221-9aab-bb0b98fb2652)


### InitializeSpawning

initialize spawning does the spawning, spawns the fish at the start and during the game it looks at the size of the spawning area before spawning and adds them to the hierachy when spawned under parent

![Screenshot 2025-03-26 145821](https://github.com/user-attachments/assets/8d4c48ea-f376-4c8d-b036-7ad70ccb2853)

### gizmos

gizmos is to show the size of the spawn erea per spawnpoint

![Screenshot 2025-03-26 150439](https://github.com/user-attachments/assets/b40f0eb9-1c9c-4fd8-af2b-75fe4e8b7d33)


