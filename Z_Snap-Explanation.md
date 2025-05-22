# Snap
Snapping mechanic, is responsible for placing the object in the right place and rotation. So that the house looks good and isnt shambled in the end product while playing.
## Inspector
- checks if it is a wallroof, to place it in a other way.
- ![iswallroof](https://github.com/user-attachments/assets/f19e0a7f-0db4-40ec-88da-74b9969fceb9)
- The id for snapping, in order to snap to the right place.
- ![snapId](https://github.com/user-attachments/assets/e2f1c89e-d5b9-44e9-8cee-0738a40c8528)
- (made by ruben)
- ![walls](https://github.com/user-attachments/assets/83569cb3-6651-49d0-8735-6b82da463192)
- to check if the block is placed, if it isnt it will snap the wall
- ![block placed](https://github.com/user-attachments/assets/109197fc-5722-4c01-a5d1-79436f01b9d2)
- the objects you can pick up, used for making them dissappear when placed
- ![Hookpoints](https://github.com/user-attachments/assets/2be24b23-1db4-4c44-a2c4-9aea5491ebe2)

## Script
The script is made with inheriting the ICommand interface in order to make it easy to call from other scripts
### Update
- checks if its able to snap to an object, if it is it will than check for the input of an f key.
- after all that it will snap to the rotation and position of the corresponding wall where it needs to snap to.
- if the object is able to snap, it will show UI with the text "press f to place"
```
    private void Update()
    {
        // Check if any valid snap positions are in range
        if (_snapPosition.Count > 0)
        {
            foreach (var snapPos in _snapPosition)
            {
                if (!snapPos.hasObjectsInHere && snapPos.snapId == snapId)
                {
                    colposition = snapPos.transform.position;
                    colRotation = snapPos.transform.rotation;
                    isInValidTrigger = true;
                }
                else if (_isBuildingBlock == false)
                {
                    isInValidTrigger = false;
                    UIplace.SetActive(false);
                }
            }
        }

        // Show snap UI and allow placement with F key
        if (isInValidTrigger && _isBuildingBlock == true)
        {
            UIplace.SetActive(true);

            if (Input.GetKeyDown(KeyCode.F))
            {
                Invoke(); // Place the object
                _isBuildingBlock = false;
                placed++;
                invisableWall.SetActive(false);
                decoratedWall.SetActive(true);
                gameObject.SetActive(this.gameObject);
            }
        }

        // Lock the object to the snap position once placed
        if (isplaced)
        {
            transform.position = colposition;
            transform.rotation = colRotation;
        }

        // Win condition: load "Won" scene if enough blocks are placed
        if (placed >= 6)
        {
            NetworkManager.Singleton.SceneManager.LoadScene("Won", LoadSceneMode.Single);
        }
    }
```
### OnTriggerstay
- if its in the object of the blueprint house(the house where the player places all the objects) it checks whether the object has the right tag.
- if it does, it will add it to the list of snap positions for the script to know when it is placeable.
```
    // When inside a trigger collider with the "BuildPosition" tag, register the snap point
    void OnTriggerStay(Collider other)
    {
        if (other.CompareTag("BuildPosition"))
        {
            SnapPosition snap = other.GetComponent<SnapPosition>();
            
            if (snap != null && !_snapPosition.Contains(snap))
            {
                _snapPosition.Add(snap);
            }
        }
    }
```
### OnTriggerExit
- if it exits the blueprint house, it will clear snap positions and disables the "press f to place" UI.
```
    // When exiting a snap zone, clear the snap list and hide UI
    void OnTriggerExit(Collider other)
    {
        _snapPosition.Clear();
        UIplace.SetActive(false);
    }
}
```