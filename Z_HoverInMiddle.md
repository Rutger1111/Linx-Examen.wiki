# Hover in middle explanation
this script prevents a bug that causes the building block to stick to one hoockpoint.
![image](https://github.com/user-attachments/assets/913ee349-cffb-405a-83b5-db37cbe58823)

## inspector!
- Hookpoint1 and hookpoint2 are Gameobject variables used to decide the the middle point of the two hookpoints(the grabbable objects to move the buildingblock).

- [image](https://github.com/user-attachments/assets/a671073f-9fe7-44b9-b1a9-9d588f95d7f8)
## script
- this piece of script is responcible for the calculations for the middle point, and make the object rotate with the objects
`    void LateUpdate()
    {
            if (_hookPoint1 != null && _hookPoint2 != null)
            {
            if (_hookPoint1 == null || _hookPoint2 == null) return;

            // 1. Move to midpoint
            Vector3 midpoint = (_hookPoint1.transform.position + _hookPoint2.transform.position) / 2f;
            transform.position = midpoint;

            // 2. Calculate direction from point 1 to point 2
            Vector3 hookDirection = (_hookPoint2.transform.position - _hookPoint1.transform.position).normalized;
            if (hookDirection == Vector3.zero) return;

            // 3. Rotate object's UP axis to face the hook direction
            Quaternion rotationToHook = Quaternion.FromToRotation(Vector3.left, hookDirection);
            rotationToHook.eulerAngles = new Vector3(rotationToHook.eulerAngles.x -90, rotationToHook.eulerAngles.y + 90, rotationToHook.eulerAngles.z + 90);
            // 4. Apply +90° rotation around the Y-axis
            Quaternion yOffset = Quaternion.Euler(0, 90f, 0);
            transform.rotation = rotationToHook * yOffset;
        }
        else
        {
            Debug.LogWarning("Please assign both GameObjects.");
        }
    }`