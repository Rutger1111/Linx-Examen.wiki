## Code links
### Fish base Class
- Fish [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fish.cs)
### Fish classes
- FPrey [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fishes/FPrey.cs)
- FPredator [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fishes/FPredator.cs)
### Commands
- Bite [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Bite.cs)
- Allured [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Allured.cs)
- Caught [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Caught.cs)
- Hunting [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Hunting.cs)
- Roaming [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Roaming.cs)
### Interface
- ICommand [Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Interfaces/ICommand.cs)
### Enum
- ICommand [Here](https://github.com/Rutger1111/Linx-Examen/tree/main/Linx/Assets/_project/Scripts/FishSystem/Enums)
## Z_Fish System Explanation
- this system is responsible for the fishes their behavior, it makes them able to hunt the bait, swim and be allured.
![ezgif com-crop(1)](https://github.com/user-attachments/assets/4a026ab5-6f43-4617-8145-5b279bcf6863)


## inspector explanation

### Timer

timer settings timer reset is for what the timer is after reset and timer is how long first check is.
<br>

![timer](https://github.com/user-attachments/assets/28e36aa8-5921-4a4f-ae7f-906a7f0e4f77)
<br>

### Fish Roaming settings

settings for the swimming boundaries height (fish Low, fish Height) and width bounderies (fishMaxRight, fishMaxLeft) and speed <br>

![fish roaming settings](https://github.com/user-attachments/assets/4be81a6a-7680-41f3-a846-35d3ce746cb1)

### Prey commands

commands for the prey, commands are what the prey executes when in said state. For example if it is in Roaming state it calls the roamingCommand.

![commandsFprey](https://github.com/user-attachments/assets/e7482dec-c535-4180-80c8-39c5533e239e) <br>

### Hunting commands

Commands for the hunting fish <br>

![commands1](https://github.com/user-attachments/assets/5f9e1b7f-3c8a-4913-8735-139ab58b3d01) <br>

### Behaviour settings

The settings for the chances for each state and the required distance for allured <br>

![behaviour](https://github.com/user-attachments/assets/29ded0c6-e3a4-45b1-989e-613c2feef41e) <br>

### code explanation
The fish system exists out of 11 scripts, some are commands, fishes, fish baseclass and enum for states.

### Fish base class
the fish base class is a abstract class which contains the basics for a fish
## Code Link
### CheckState()
[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fish.cs)
### CheckState()
<table>
  <tr>
    <td width="33%" align="left">
      - <strong>Checkstate()</strong>: Checks and rolls, in order to change the fish its state
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/fed19ba9-9988-4987-b089-5de5a88b7053">
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/9fda2493-0895-4a9c-b40d-6b23ecada08b">
    </td>
  </tr>
</table>

### Predator


it's made so that you can easily make another type of fish, like i did with the predator fish which can kill you:
### Code Link

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fishes/FPredator.cs)
<table>
  <tr>
    <td width="33%" align="left">
      - <strong>Start()</strong>: Calls the Start() from the inherited Fish script, thus reusing what was made in fish.cs
      - <strong>Update()</strong>: Calls the Update() from the inherited Fish script, thus reusing what was made in fish.cs
      - <strong>Override CheckState()</strong>: overrides the inherited checkstate to alter how the fish behaves
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/a73e7373-f1b1-40b6-86a7-08fb9ad5db55">
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/a616b857-1073-4f7a-af09-7ec855ef53a2">
    </td>
  </tr>
</table>

And the system is allso made to be able to add commands eassily as the bite command:
### Code Link

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Bite.cs)
<table>
  <tr>
    <td width="33%" align="left">
      - <strong>grab()</strong>: Lowers the crane arm while holding down the left mouse button. Releasing the button lifts the arm back up.
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/af7c2a0b-fd7b-4a81-b689-2aa43d8d1168">
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/a616b857-1073-4f7a-af09-7ec855ef53a2">
    </td>
  </tr>
</table>
![biteCommand](https://github.com/user-attachments/assets/af7c2a0b-fd7b-4a81-b689-2aa43d8d1168)
