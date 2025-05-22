## PickUp System

[Project Repository](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/PickUp.cs)

This system allows players to pick up and drop nearby physics objects over the network using Unity Netcode. Ownership is transferred to allow local manipulation, and objects are visually attached to a pickup point using joints.

![2025-05-2212-28-07-ezgif com-video-to-gif-converter (2)](https://github.com/user-attachments/assets/7cabaf05-1991-4c90-b63e-d7c5d5a47ce6)


## Usage

Objects are picked up using a ConfigurableJoint, which connects the object to a specified pickup position on the player. Ownership and state are synchronized using Netcode.

* Press E to pick up the nearest object within range.
* Press E again to drop the currently held object.

## External Dependencies

* Netcode for GameObjects – Used for RPCs and ownership handling.
* Custom scripts:
   * PickUpItem.cs – Tracks if an object is currently held using a NetworkVariable<bool>.
   * Gravity.cs – Manages gravity state of objects.
   * Snap.cs – Tracks whether the object is held using isPickedUp counter.

## Code Explanation

### Update()

Checks if the local player owns this object.
If true:

* Scans for nearby pick-up objects.
* Handles input:

    * Press E to pick up the closest object if not holding anything.
    * Press E again to drop the held object via server request.

* Maintains or removes the joint based on pickup state.


<img src="https://github.com/user-attachments/assets/e9650df5-96da-4b00-83f7-1a8f482c613f" width="1500" />

### TryPickUp()
Loops through nearby pickup-able objects.
Finds one that:

* Has a PickUpItem component.
* Isn’t currently held. Then sends a pickup request to the server.


<img src="https://github.com/user-attachments/assets/f2100038-d5b4-424f-b2ed-5009701b3062" width="1500" />


###  UpdateJointLogic()

If an object is held:

* Creates a ConfigurableJoint to attach it to the pickup point (on the player). If no object is held:
* Destroys the joint to release the object.

<img src="https://github.com/user-attachments/assets/6e8980d7-297f-4d65-bd6d-6b5f93ba90c1" width="1500" />

### FindNearbyObjects()
Finds all objects with the specified tag (like "moveAbleObject").
Checks distance to see if they are within pickup range.
Stores valid objects in a list.


<img src="https://github.com/user-attachments/assets/106bcfd9-b12a-492b-af03-a987549f15b2" width="1500" />

### RequestPickUpServerRpc()

Runs on the server:

* Transfers network ownership to the player.
* Disables gravity.
* Sets the IsHeld flag to true.
* Calls a ClientRpc to confirm the pickup on the client side.


<img src="https://github.com/user-attachments/assets/696281ab-d0a0-45c0-aeff-91d8fa945781" width="1500" />


###  RequestDropServerRpc()
Also runs on the server:

* Sets IsHeld to false.
* Re-enables gravity.
* Removes ownership of the object.
* Calls a ClientRpc to clear the local held object reference.


<img src="https://github.com/user-attachments/assets/d8ed9f62-c17d-4d36-9a97-c8b0db6a50a7" width="1500" />



###  OnDrawGizmosSelected()
Draws a red sphere in the Scene view to show the pickup detection range for debugging.

<img src="https://github.com/user-attachments/assets/bd4ccbf6-e1bd-41d6-8994-a6a941d467ca" width="1500" />

