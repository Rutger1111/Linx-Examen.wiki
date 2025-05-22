# Function Sheet

## Multiplayer System

<table>
  <tr>
    <td width="33%" align="center">
      <h3>Start()</h3>
      <img src="https://github.com/user-attachments/assets/4b0a687c-192f-49e8-a233-3c3d1c3462b8" width="100%">
      <p>This method Initializes Unity services and performs anonymous authentication when the game starts.</p>
    </td>
    <td width="33%" align="center">
      <h3>HandleLobbyHeartBeat()</h3>
      <img src="https://github.com/user-attachments/assets/26c070ce-1e20-45c4-8984-cbb37d9c22c9" width="100%">
      <p>This method Sends a regular heartbeat to keep the host’s lobby alive. This runs only for the host player and pings the server every 15 seconds</p>
    </td>
    <td width="33%" align="center">
      <h3>CreateLobby()</h3>
      <img src="https://github.com/user-attachments/assets/9d2d8d6e-d940-4f5e-ad05-23ba27ecd51f" width="100%">
      <p>This method creates a lobby so other players can join there lobby.</p>
    </td>
  </tr>
</table>
<table>
  <tr>
    <td width="33%" align="center">
      <h3>ListLobbies()</h3>
      <img src="https://github.com/user-attachments/assets/d30dec03-9b44-47de-871a-ba18ac9cb6a3" width="100%">
      <p>This method lists all available lobbies.</p>
    </td>
    <td width="33%" align="center">
      <h3>joinlobby()</h3>
      <img src="https://github.com/user-attachments/assets/3717f3e5-417a-4c7e-aec3-38fdf2219432" width="100%">
      <p>This method allows players to join lobby's.</p>
    </td>
    <td width="33%" align="center">
      <h3>PlayersJoined()</h3>
      <img src="https://github.com/user-attachments/assets/aa8dbb6b-6617-4d83-b419-58ddbf037653" width="100%">
      <p>This method actives ui to show other players have joined the lobby.</p>
    </td>
  </tr>
</table>

## Third Person Camera

<table>
  <tr>
    <td width="33%" align="center">
      <h3>Update()</h3>
      <img src="https://github.com/user-attachments/assets/47b34d95-9eb7-40a3-a10d-3655cdc238b5" width="100%">
      <p>This method makes it so that the camera can follow to player.</p>
    </td>
    <td width="33%" align="center">
      <h3>rotationFollow()</h3>
      <img src="https://github.com/user-attachments/assets/31a1be0e-9b42-4e87-9432-a15f543be811" width="100%">
      <p>This method allows players to join lobby's.</p>
    </td>
    <td width="33%" align="center">
      <h3>OnNetworkSpawn()</h3>
      <img src="https://github.com/user-attachments/assets/f23a9508-947f-47dc-8843-7a4f6d945a9a" width="100%">
      <p>This method runs only at the start of the game and enables the camera for your player.</p>
    </td>
  </tr>
</table>

## Crane Control

<table>
  <tr>
    <td width="33%" align="center">
      <h3>Drive() & Turn()</h3>
      <img src="https://github.com/user-attachments/assets/28b5669e-12f4-487c-ab63-5dc408002399" width="100%">
      <p>This method handles driving and steering the crane.</p>
    </td>
    <td width="33%" align="center">
      <h3>BaseRotate()</h3>
      <img src="https://github.com/user-attachments/assets/12d2e89f-dd4e-4ddf-906b-182214c90cd5" width="100%">
      <p>This method rotates the crane base independently of the wheels.</p>
    </td>
    <td width="33%" align="center">
      <h3>MoveArm() & MoveHook()</h3>
      <img src="https://github.com/user-attachments/assets/47c400c0-ecf4-436d-b70c-b539c9e3f93b" width="100%">
      <p>This method operates the crane arm and the hook (we're not using the hook function).</p>
    </td>
  </tr>
</table>

## RopeBuilder

<table>
  <tr>
    <td width="33%" align="center">
      <h3>Instantiate settings</h3>
      <img src="https://github.com/user-attachments/assets/a4837441-9360-4af9-b9ab-8a97964310d7" width="100%">
      <p>This method sets the instantiated rope segment at the correct position and makes it a child of the anchor object where the rope is connected.</p>
    </td>
    <td width="33%" align="center">
      <h3>BaseRotate()</h3>
      <img src="https://github.com/user-attachments/assets/85ad967b-cfee-42d6-b25d-d3ea09ced919" width="100%">
      <p>This method locks the joint motion and angular motion so the rope segments can’t move too freely and behave like a real rope.</p>
    </td>
    <td width="33%" align="center">
      <h3>Soft spring settings</h3>
      <img src="https://github.com/user-attachments/assets/58648186-b1c0-4b42-957a-aeae582b6fad" width="100%">
      <p>This method sets the soft spring settings so you can make the rope stretchy or stiff.</p>
    </td>
  </tr>
</table>

<h1 align="center">Old Game</h1>

## Slider Game

<table>
  <tr>
    <td width="33%" align="center">
      <h3>HandleInput</h3>
      <img src="https://github.com/user-attachments/assets/e2e8febe-a0c7-488f-ae38-8dbdc6e8c94c" width="100%">
      <p>This function handles all key inputs.</p>
    </td>
    <td width="33%" align="center">
      <h3>CheckSliderMatch</h3>
      <img src="https://github.com/user-attachments/assets/88d23829-f885-46fa-8e35-75a277b974c1" width="100%">
      <p>This function checks if the slider is within 20 units of the target and turns the minigame off.</p>
    </td>
    <td width="33%" align="center">
      <h3>UpdateSlider</h3>
      <img src="https://github.com/user-attachments/assets/08825df7-832c-4488-b0c4-23db881a400b" width="100%">
      <p>This function moves the slider handle left to right and back again until the game ends or is deleted.</p>
    </td>
  </tr>
</table>
