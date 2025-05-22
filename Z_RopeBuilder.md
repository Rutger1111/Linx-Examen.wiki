<h1> 🔧 RopeBuilder </h1>

<h3> 🐍 BuildRope Method </h3>

<table>

<tr>
  <td width="33%" align="left">
    - Initial inspector values: <br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Spacing: <strong>0.08</strong> <br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Segment Count: <strong>5</strong><br><br>
    - Updated values: <br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Spacing changed to <strong>0.035</strong> <br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Segment count changed to <strong>10</strong>
  </td>
  <td width="67%" align="left">
    <div style="display: flex; gap: 10px;">
      <img width="31%" src="https://github.com/user-attachments/assets/7f2d8145-bbd9-47c5-b043-1fcc91e80804">
      <img width="31%" src="https://github.com/user-attachments/assets/b14cb55a-3935-4e8c-8ea1-5aedbdd02192">
      <img width="31%" src="https://github.com/user-attachments/assets/8f6be23e-32ca-4c10-abfa-ca126bbc19bc">
    </div>
  </td>
</tr>

<tr>
  <td width="33%" align="left">
    - The rope is fully customizable via the inspector:<br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Choose the rope segment prefab<br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Set segment count and spacing<br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Assign a start point (where the rope hangs from)<br>
      &nbsp;&nbsp;&nbsp;&nbsp;• Assign an object to hang from the bottom
  </td>
  <td width="67%" align="left">
    <img width="60%" src="https://github.com/user-attachments/assets/e787896a-7629-4c7c-80b0-f7e68b820146">
  </td>
</tr>

<tr>
  <td width="33%" align="left">
    - Each segment is initialized in a <code>for</code> loop.<br>
    - Variables such as Rigidbody and transforms are set up here.<br>
    - The new segment becomes the new <code>lastSegment</code>, so the next iteration can reference it for positioning and connections.
  </td>
  <td width="67%" align="left">
    <img width="75%" src="https://github.com/user-attachments/assets/9960d684-88f6-4b17-8867-ab9537acdc5a">
  </td>
</tr>

<tr>
  <td width="33%" align="left">
    - <code>joint.connectedBody</code> links each segment's joint to the previous segment.<br>
    - This ensures the rope behaves correctly, simulating realistic joint physics.
  </td>
  <td width="67%" align="left">
    <img width="75%" src="https://github.com/user-attachments/assets/0802476c-4ca7-4609-970e-8406d9ef42c1">
  </td>
</tr>

<tr>
  <td width="33%" align="left">
    - Sets the rope’s stretchiness and damping behavior, allowing for springy or stiff effects depending on configuration.
  </td>
  <td width="67%" align="left">
    <img width="75%" src="https://github.com/user-attachments/assets/ea583c6a-0837-4e59-9c16-263e9cd0ac37">
  </td>
</tr>

<tr>
  <td width="33%" align="left">
    - Applies the same joint settings for the final segment and the object attached to the end of the rope.
  </td>
  <td width="67%" align="left">
    <img width="75%" src="https://github.com/user-attachments/assets/b4facd6b-7285-4e68-9a1d-f699cf584d32">
  </td>
</tr>

</table>
