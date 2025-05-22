<h1>🍬 Candycrane – Functional Design Document</h1>

<h2>📝 Game Overview</h2>
<img align="right" width="28%" src="https://github.com/user-attachments/assets/438217c5-7bb5-49cd-af12-e7c456169db2">
<img align="right" width="25%" src="https://github.com/user-attachments/assets/4fb76dbf-1327-4393-be7e-7dc0bcb3518b">

<ul>
  <li><strong>Title:</strong> Candycrane</li>
  <li><strong>Genre:</strong> Cooperative Puzzle / Physics Simulation</li>
  <li><strong>Players:</strong> 2 (online multiplayer)</li>
  <li><strong>Platform:</strong> PC</li>
  <li><strong>Objective:</strong> Collaborate to build a gingerbread house using candy-themed cranes.</li>
</ul>

<h2>🕹️ Core Gameplay Loop</h2>
<ol>
  <li>Each player controls their crane to pick up and place blocks together.</li>
  <li>Both players must grab the same block from different sides.</li>
  <li>Successfully build the house to complete the level.</li>
  <li>A timer tracks how fast the house is built.</li>
</ol>

<h2>🧱 Game Elements</h2>

<h3>🎮 Player Cranes</h3>
<img align="right" width="25%" src="https://github.com/user-attachments/assets/91d84b60-ae45-4893-8b97-4aa69a699373">

<ul>
  <li><strong>Movement:</strong> W/S to drive, A/D to rotate</li>
  <li><strong>Crane Arm:</strong> Hold left mouse button to lower the arm, release to raise</li>
</ul>

<h3>🏗️ Building Blocks</h3>

<ul>
  <li>Types: Walls, Roofs</li>
  <li>All blocks have physics (rigidbodies)</li>
  <li>Different shapes and sizes for difficulty</li>
  <li>Blueprint outlines help guide placement</li>
  <li>Blocks snap into place if close to the correct location</li>
</ul>

<img align="right" width="25%" src="https://github.com/user-attachments/assets/5c0baae5-b0b9-4d0e-9a1f-b7c91f16fa2a">

<h3>🧲 Crane Magnet</h3>
<ul>
  <li>Can lift one block at a time</li>
  <li>Attaches to magnetic points on blocks</li>
  <li>Use <strong>E</strong> to pick up and drop blocks</li>
</ul>

<img align="right" width="15%" src="https://github.com/user-attachments/assets/b605cc43-cdd5-4b77-b119-e273e03af0dc">

<h3>📐 Blueprint System</h3>

<ul>
  <li>Transparent outline shows the goal structure</li>
  <li>Blocks must be placed within a small margin to register as correct</li>
</ul>

<h2>⚙️ Game Mechanics</h2>

<h3>🧩 Physics</h3>
<ul>
  <li>Uses Unity’s physics system (rigidbodies, colliders)</li>
  <li>All objects react to gravity and collisions</li>
</ul>

<h3>⏱️ Timer</h3>
<ul>
  <li>Tracks how long the level takes</li>
  <li>Displayed at the end of the level</li>
</ul>

<h2>📊 UI / HUD</h2>

<ul>
  <li>Gingerbread/cookie themed UI</li>
  <li>Frosting-styled text</li>
  <li>Crunch sound effects when clicking</li>
  <li>Blueprint overlay visible during gameplay</li>
  <li>Controls help screen</li>
  <li>Buttons: Restart, Quit, Play</li>
</ul>

<h2>🎨 Art & Sound (WIP)</h2>

<ul>
  <li>Gingerbread blocks (candy canes, icing, chocolate roofs)</li>
  <li>Stylized candy-themed cranes</li>
  <li>Festive, joyful background music</li>
</ul>

<hr>

<h1 align="center">🗃️ Archived Project: Pirate Bait</h1>

<h2>🎣 Game Concept</h2>
<img align="right" width="25%" src="https://github.com/user-attachments/assets/4c1d0b92-72c1-4c05-95be-8cd577d9faa8">

<p>
Pirate Bait was a 2-player fishing game where players cooperated to catch fish while avoiding underwater dangers. One player handled vertical bait movement, the other controlled left/right movement. A DDR-style minigame appeared when catching fish, requiring cooperation to succeed.
</p>

<h3>🌀 Gameplay Loop</h3>
<ul>
  <li>Join lobby → start game → fish together</li>
  <li>Survive 5 minutes → sell caught fish</li>
  <li>Buy upgrades between rounds</li>
</ul>

<h3>🎮 Player Roles</h3>
<ul>
  <li><strong>Player 1:</strong> Controls vertical movement, sees radar, shoo birds</li>
  <li><strong>Player 2:</strong> Controls horizontal movement, catches fish</li>
</ul>

<h3>🐟 Fish Types</h3>
<ul>
  <li><strong>Predator:</strong> Can kill players</li>
  <li><strong>Scavenger:</strong> Attracted to dead bait</li>
  <li><strong>Prey:</strong> Regular fish with neutral behavior</li>
</ul>

<h3>⚠️ Dangers</h3>
<ul>
  <li>Player 2 can die from predators or oxygen depletion</li>
  <li>Predators can chase and kill players</li>
</ul>

<h3>🛠️ Upgrades</h3>
<ul>
  <li>Oxygen tanks (drown slower)</li>
  <li>Flashlights (see further)</li>
  <li>Fish torpedoes (auto-send fish to surface)</li>
</ul>

<h3>📘 Fish Index</h3>
<ul>
  <li>Aquarium shows caught fish</li>
  <li>Click to view details</li>
</ul>

<h3>🎨 Concept Art</h3>
<!-- Consider converting these into a collapsible gallery using <details> for organization -->
<img width="30%" src="https://github.com/user-attachments/assets/d049d193-a176-4872-b3c7-2069ebfc6706">
<img width="30%" src="https://github.com/user-attachments/assets/6a62e5fe-0115-46c5-8c1a-dddfe2afd624">
<img width="30%" src="https://github.com/user-attachments/assets/23f46aa8-fc6c-4217-a8f1-17d5e354ca17">

<h3>🧠 Reason for Archiving</h3>
<p>The project was discontinued to focus on a stronger core gameplay concept: Candycrane.</p>
