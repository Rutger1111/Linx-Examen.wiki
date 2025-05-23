# Snap
Snapping mechanic, is responsible for placing the object in the right place and rotation. So that the house looks good and isnt shambled in the end product while playing.
## Code Link
- Snapping [code](https://github.com/Rutger1111/Linx-Examen/blob/main/Linx/Assets/_New%20Game/Scripts/Snapping/Snap.cs)
## Inspector
- checks if it is a wallroof, to place it in a other way.
- ![iswallroof](https://github.com/user-attachments/assets/f19e0a7f-0db4-40ec-88da-74b9969fceb9)
- The id for snapping, in order to snap to the right place.
- ![snapId](https://github.com/user-attachments/assets/e2f1c89e-d5b9-44e9-8cee-0738a40c8528)
- 
- ![walls](https://github.com/user-attachments/assets/83569cb3-6651-49d0-8735-6b82da463192)
- to check if the block is placed, if it isnt it will snap the wall
- ![block placed](https://github.com/user-attachments/assets/109197fc-5722-4c01-a5d1-79436f01b9d2)
- the objects you can pick up, used for making them dissappear when placed
- ![Hookpoints](https://github.com/user-attachments/assets/2be24b23-1db4-4c44-a2c4-9aea5491ebe2)

## Script
The script is made with inheriting the ICommand interface in order to make it easy to call from other scripts
### Update()
<table>
  <tr>
    <td width="33%" align="left">
      - <strong>Snapping</strong>: when there is a snap position, then snap when f is pressed.
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/6ccb95dd-df33-4797-afa5-eddb221dc0f3">
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/1f5bc6e0-54f7-4a72-97d5-02ddf01adcf8">
    </td>
  </tr>
</table>

### OnTriggerstay
<table>
  <tr>
    <td width="33%" align="left">
      - <strong>OnTriggerEnter()</strong>:when it enters the trigger, it will add the object to snappositions.
      - <strong>OnTriggerExit()</strong>:when there is something in the snap positions, it will show "F to place".
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/236be51c-de87-43c3-b0cf-ba028d901360">
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/fb673b06-a9fb-4642-bc8f-55f260ac4170">
    </td>
  </tr>
</table>


### OnTriggerExit
<table>
  <tr>
    <td width="33%" align="left">
      - <strong>Snapping</strong>: when there is a snap position, then snap when f is pressed.
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/682fc7e9-0c54-48ba-a02c-12385fc97553">
    </td>
    <td width="33%" align="left">
      <img width="100%" src="https://github.com/user-attachments/assets/c9804d2d-054b-491e-a7d7-664510a350e6">
    </td>
  </tr>
</table>
