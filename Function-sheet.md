# Function Sheet

## Crane Control

<table>
  <tr>
    <td width="33%" align="center">
      <h3>Drive() & Turn()</h3>
      <img src="https://github.com/user-attachments/assets/28b5669e-12f4-487c-ab63-5dc408002399" width="100%">
      <p>this Method is for the driving and steering of the crane.</p>
    </td>
    <td width="33%" align="center">
      <h3>BaseRotate()</h3>
      <img src="https://github.com/user-attachments/assets/12d2e89f-dd4e-4ddf-906b-182214c90cd5" width="100%">
      <p>this method rotates the base of the crane independent of the wheels.</p>
    </td>
    <td width="33%" align="center">
      <h3>MoveArm() & MoveHook()</h3>
      <img src="https://github.com/user-attachments/assets/47c400c0-ecf4-436d-b70c-b539c9e3f93b" width="100%">
      <p>this method opperates the crane arm and the hook (we're not gonna use the hook function).</p>
    </td>
  </tr>
</table>

## RopeBuilder

<table>
  <tr>
    <td width="33%" align="center">
      <h3>Instantiate settings</h3>
      <img src="https://github.com/user-attachments/assets/a4837441-9360-4af9-b9ab-8a97964310d7" width="100%">
      <p>this Method sets the instantiated rope segment at the correct position and makes it a child of the anchor object, where the rope is connected.</p>
    </td>
    <td width="33%" align="center">
      <h3>BaseRotate()</h3>
      <img src="https://github.com/user-attachments/assets/85ad967b-cfee-42d6-b25d-d3ea09ced919" width="100%">
      <p>this method locks the joint motion and joint angularMotion, so that the rope segments cant move to freely and act like a rope.</p>
    </td>
    <td width="33%" align="center">
      <h3>soft spring settings</h3>
      <img src="https://github.com/user-attachments/assets/58648186-b1c0-4b42-957a-aeae582b6fad" width="100%">
      <p>this method sets the softspring settings, so that you can make the rope stretch or really stiff.</p>
    </td>
  </tr>
</table>

<h1 align="center"> Old Game</h1>

## Slider Game

<table>
  <tr>
    <td width="33%" align="center">
      <h3>HandleInput</h3>
      <img src="https://github.com/user-attachments/assets/e2e8febe-a0c7-488f-ae38-8dbdc6e8c94c" width="100%">
      <p>this function is for all the KeyInputs</p>
    </td>
    <td width="33%" align="center">
      <h3>CheckSliderMatch</h3>
      <img src="https://github.com/user-attachments/assets/88d23829-f885-46fa-8e35-75a277b974c1" width="100%">
      <p>this function checks to see if you land the slider 20 units near the target unit and turns the mini game off.</p>
    </td>
    <td width="33%" align="center">
      <h3>UpdateSlider</h3>
      <img src="https://github.com/user-attachments/assets/08825df7-832c-4488-b0c4-23db881a400b" width="100%">
      <p>this function makes the handle of the slider go from left to right and then back to the left, until the game is turned off or deleted.</p>
    </td>
  </tr>
</table>