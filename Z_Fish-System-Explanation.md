## Spawning Manager explanation

gif here off gameplay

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

## code explanation
The fish system exists out of 11 scripts, out off which are commands, fishes, fish baseclass and enum for states.

### Fish base class


