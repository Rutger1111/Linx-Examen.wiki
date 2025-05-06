<h1> 🔧RopeBuilder </h1>

<h2> 📑Methods </h2>

<h3> 🐍BuildRope </h3>

<table>
<tr>
<td width="33%" align="left">

- every variable that needs to be set for every segment is done inside the for loop
- This part sets all the initial variables like the rigidbody and instantiates the segments
- every time a new segment is made the new segment becomes last segment, so that when you instantiate the new segment you can still use the previous segments position using the variable "lastsegment".

</td>

<td width="33%" align="left">

<img align="left" width="90%" height="90%" src="https://github.com/user-attachments/assets/9960d684-88f6-4b17-8867-ab9537acdc5a">

</td>
</tr>
<tr>

<td width="33%" align="left">

- joint.connectBody connects the joint to the last segment joint, so the joint from the segment that was instantiated before this segment.
- this part sets all the settings for the joints correct so that it acts like a rope.

</td>
<td width="33%" align="left">

<img align="left" width="90%" height="90%" src="https://github.com/user-attachments/assets/0802476c-4ca7-4609-970e-8406d9ef42c1">

</td>
</tr>

<tr>

<td width="33%" align="left">

- this sets the stretchiness and the dampening effect of the rope

</td>
<td width="33%" align="left">

<img align="left" width="90%" height="90%" src="https://github.com/user-attachments/assets/ea583c6a-0837-4e59-9c16-263e9cd0ac37">

</td>
</tr>

<tr>

<td width="33%" align="left">

- this does the exact same but only for the attachment that gets added last.

</td>
<td width="33%" align="left">

<img align="left" width="90%" height="90%" src="https://github.com/user-attachments/assets/b4facd6b-7285-4e68-9a1d-f699cf584d32">

</td>
</tr>

</table>