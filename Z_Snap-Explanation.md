# Snap
## Inspector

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