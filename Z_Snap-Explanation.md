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
```csharp
// Unity/Netcode + Custom Snap System for building placement
using System;
using System.Collections.Generic;
using FishSystem;
using NUnit.Framework;
using Unity.Mathematics;
using Unity.VisualScripting;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UIElements;
using Unity.Netcode;

public class Snap : ICommand
{
    // Public and serialized fields related to snap behavior
    public bool _isBuildingBlock = true;
    public int placed;
    public int isPickedUp;
    [SerializeField] private bool isWallRoof = false;
    public GameObject UIplace;
    private Vector3 _pos;
    private Quaternion _rot;
    private Vector3 _hookPos1;
    private Quaternion _hookRot1;
    private Vector3 _hookPos2;
    private Quaternion _hookRot2;
    public List<SnapPosition> _snapPosition = new List<SnapPosition>();
    public GameObject _hookObject1;
    public GameObject _hookObject2;
    
    private bool isInValidTrigger = false;
    private bool isplaced = false;
    public Vector3 colposition;
    public Quaternion colRotation;
    public int snapId;

    public GameObject invisableWall;
    public GameObject decoratedWall;

    // Initializes rotation/position values, enables physics, and disables the UI placement prompt
    void Start()
    {
        _rot = transform.rotation;
        _pos = transform.position;
        _hookPos1 = _hookObject1.transform.position;
        _hookRot1 = _hookObject1.transform.rotation;
        _hookPos2 = _hookObject2.transform.position;
        _hookRot2 = _hookObject2.transform.rotation;
        
        GetComponent<Rigidbody>().isKinematic = false;
        UIplace.SetActive(false);
    }

    // Handles snapping logic, UI prompts, user input (F key), and win condition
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

    // When exiting a snap zone, clear the snap list and hide UI
    void OnTriggerExit(Collider other)
    {
        _snapPosition.Clear();
        UIplace.SetActive(false);
    }

    // Not implemented ICommand interface method (used for fish-related interaction)
    public override void Invoke(Fish fish)
    {
        throw new System.NotImplementedException();
    }

    // Places the building block if picked up; disables hooks and finalizes placement
    public void Invoke()
    {
        if (isPickedUp > 0)
        {
            isplaced = true;

            // Hide snap helper visuals
            _hookObject1.SetActive(false);
            _hookObject2.SetActive(false);

            Debug.Log("Snap placement invoked");
        }
    }
}
```