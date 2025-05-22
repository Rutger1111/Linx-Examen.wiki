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

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fish.cs)

` 
        /// Called when the fish is initialized. Finds the bait and sets the initial state.

        protected void Start()
        {
            bait = GameObject.Find("Hook");
            state = EStates.Roaming;
        }


        /// Called every frame. Handles the timer countdown and invokes behavior based on current state.

        protected void Update()
        {
            // Countdown timer and check for state transition when time is up
            if (_timer - Time.deltaTime <= 0){
                _timer = 1;
                CheckState();
            }
            else{
                _timer -= Time.deltaTime;
            }

            // Invoke the command associated with the current state
            switch(state){
                case (EStates.Roaming):
                    roamingCommand.Invoke(this);
                    break;
                case (EStates.Allured):
                    alluredCommand.Invoke(this);
                    break;
                case (EStates.Hunting):
                    huntingCommand.Invoke(this);
                    break;
                case (EStates.Caught):
                    caught.Invoke(this);
                    break;
                case (EStates.Biting):
                    biteCommand.Invoke(this);
                    break;
            }            
        }


        /// Determines if the fish should transition to a different state based on current conditions and random chance.

        public virtual void CheckState()
        {
            // If bait is close and fish is roaming, possibly become allured
            if (Vector3.Distance(transform.position, bait.transform.position) < alluredDistance && state == EStates.Roaming){
                bool rolled = P_Roll(alluredChance);
                state = rolled == true ? EStates.Allured : EStates.Roaming;
                
                if (state == EStates.Allured){
                    return;
                }
            }

            // If already allured, possibly go back to roaming, or start biting
            if(state == EStates.Allured){
                state = P_Roll(roamingChance) == true ? EStates.Roaming : EStates.Allured;
                if (state == EStates.Allured){
                    state = P_Roll(biteChance) == true ? EStates.Biting : EStates.Allured;
                }
                return;
            }

            // If biting, possibly go back to roaming
            if(state == EStates.Biting){
                state = P_Roll(roamingChance) == true ? EStates.Roaming : EStates.Biting;
            }
        }


        /// Performs a percentage roll (0-100) to determine chance-based outcomes.
        /// Returns true if roll is within the given percentage.

        protected bool P_Roll(int percentageChance){
            return Random.Range(0, 100) <= percentageChance;
        }
`

it's made so that you can easily make another type of fish, like i did with the predator fish which can kill you:
### Code Link

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Fishes/FPredator.cs)

```csharp
public class FPredator : Fish
{
    /// <summary>
    /// Called when the object is initialized.
    /// Uses new to override and call the base Fish.Start().
    /// </summary>
    new void Start()
    {
        base.Start();
    }

    /// <summary>
    /// Called once per frame.
    /// Uses `new` to override and call the base Fish.Update().
    /// </summary>
    new void Update()
    {
        base.Update(); 
    }

    /// <summary>
    /// Custom state logic for predator fish.
    /// If close enough to bait while roaming, has a chance to enter Hunting state.
    /// While hunting, has a chance to continue hunting or return to roaming.
    /// </summary>
    public override void CheckState()
    {
        // If bait is nearby and fish is roaming, maybe start hunting
        if (Vector3.Distance(transform.position, bait.transform.position) < alluredDistance && state == EStates.Roaming)
        {
            state = P_Roll(25) == true ? EStates.Hunting : EStates.Roaming;
            if (state == EStates.Hunting)
            {
                return;
            }
        }

        // If already hunting, possibly keep hunting or return to roaming
        if (state == EStates.Hunting)
        {
            state = P_Roll(75) == true ? EStates.Hunting : EStates.Roaming;
        }
    }
}
```

And the system is allso made to be able to add commands eassily as the bite command:
### Code Link

[Here](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_project/Scripts/FishSystem/Commands/Bite.cs)
```
public class Bite : ICommand
{
    private Fish _thisFish;

    // This method is called to initiate the bite behavior for a given fish.
    public override void Invoke(Fish fish)
    {
        _thisFish = fish;
        MoveToBait(fish.speed, fish.bait);
    }

    // Moves the fish towards the bait at a specified speed and handles orientation and interaction with the bait.
    private void MoveToBait(float speed, GameObject bait)
    {
        // Get the position of the bait.
        Vector3 position = bait.transform.position;

        // Move the fish towards the bait using linear interpolation based on speed and time.
        transform.position = Vector3.MoveTowards(transform.position, position, speed * Time.deltaTime);

        // Calculate the direction vector and the angle between the fish and the bait.
        Vector3 diff = position - transform.position;
        float angle = Mathf.Atan2(diff.y, diff.x);
        angle *= Mathf.Rad2Deg;

        // Flip the sprite vertically based on the angle (left or right facing).
        if (angle >= -90 && angle <= 90) {
            GetComponent<SpriteRenderer>().flipY = false;
        }
        else {
            GetComponent<SpriteRenderer>().flipY = true;
        }

        // Rotate the fish to face the bait.
        transform.rotation = Quaternion.Euler(0, 0, angle);

        // If the fish is close enough to the bait, trigger the bait's catch behavior.
        if (Vector3.Distance(transform.position, position) < 0.1f) {
            bait.GetComponent<Catch>().Invoke(_thisFish);
        }
    }
}
