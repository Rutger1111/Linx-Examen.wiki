## Third Person Camera System

[Project Repository](https://github.com/Rutger1111/Linx-Examen/tree/main/Linx/Assets/_New%20Game/Scripts/Camera)

This system ensures each local player has a functioning third-person camera that follows and rotates around their character in a multiplayer environment.

### Camera

![2025-05-2210-05-14-ezgif com-video-to-gif-converter (4)](https://github.com/user-attachments/assets/ea85e1cb-2d12-4f43-b2a5-f7c4bb9a65f3)

## Camera Overview

We use two main scripts for the third-person camera functionality:

* CameraPlayerFollow: Handles camera rotation and positioning based on mouse input.
* PlayerCameraHandler: Ensures only the local player has their camera enabled.

## CameraPlayerFollow

This script follows the player character and rotates around them based on mouse movement.

**Features:**
* Follows and orbits around the player's position.
* Adjustable distance and vertical rotation limits.
* Rotates smoothly based on mouse input.
* Only applies camera logic for the owning client.

<img src="https://github.com/user-attachments/assets/be1cc3a8-3887-447c-a1db-5fb07f1febc6" width="500" />

These settings allow for flexible third-person camera control, limiting how far the player can look up or down.

### awake()

Registers a client start callback only for the owning player.

<img src="https://github.com/user-attachments/assets/80df2aff-e159-4b46-8cb9-5f76507574ff" width="1500" />

### OnClientStarted()

* Sets the player object reference once the local client is ready.
* Parents the camera to the player, ensuring it moves with them.

<img src="https://github.com/user-attachments/assets/cf1b07a0-3c66-4d99-8be3-f7e09acd5ac6" width="1500" />

### Update()

* Reads mouse input every frame.
* Updates camera rotation within clamped vertical limits.
* Calls rotationFollow() to apply the camera movement.

<img src="https://github.com/user-attachments/assets/47b34d95-9eb7-40a3-a10d-3655cdc238b5" width="1500" />

### rotationFollow()

* Calculates a rotated position around the player.
* Adjusts camera position based on rotation, distance, and offset.
* Always looks at the player.

<img src="https://github.com/user-attachments/assets/31a1be0e-9b42-4e87-9432-a15f543be811" width="1500" />

## PlayerCameraHandler

This script ensures only the local player's camera is enabled.

### OnNetworkSpawn()

Runs when the object is spawned on the network.

* Waits one frame to ensure all objects are initialized.
* Only enables the camera if the client owns this player object.

<img src="https://github.com/user-attachments/assets/f23a9508-947f-47dc-8843-7a4f6d945a9a" width="1500" />
