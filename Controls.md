# Simulation Controls

All controls can be found by opening the side panel by pressing Escape:

<a href="http://imgur.com/NlcjKtY"><img src="http://i.imgur.com/NlcjKtY.png" title="source: imgur.com" /></a>

### Pausing and Saving
The simulation can be paused by pressing the Spacebar. This also saves the game to a file which allows the simulation to continue from where it left off next time the program is launched.

<a href="http://imgur.com/eSXX5UO"><img src="http://i.imgur.com/eSXX5UO.png" title="source: imgur.com" /></a>

The pause screen.

### Creating New Bodies
New planets are added using left click and new stars with right click. Clicking and dragging will give the orbital body a velocity in the opposite direction like a slingshot. This also displays a orbit path prediction. All bodies have a randomized name, mass, radius (derived from the mass), and texture.

### Creating New Solar Systems
The user can create a new system of planets or comets orbiting a star by pressing the O key.

### Focusing
At the beginning of the simulation, the first body is the focused body and in the center of the frame. The focus can be changed with the N key to go to the next body, the Control key to go to the nearest body to the mouse cursor, or the B key to focus on the next star.

### Zooming
The simulation can be zoomed in and out exponentially using the scroll wheel or the + and - keys.

### Movement
The focused body can be moved by the user using the arrow keys. The physics still applies to the body while it is being controlled, but the user can add velocity to it in the four directions. This may mean that other forces such as gravity and momentum are too large to be overridden by the user.

### Reseting Body Velocity
The user can reset the velocity of the focused body by pressing the M key. This immediately stops the body, but in high gravity, the body may drift when the key is held down.

### Purging Rogue Planets
The Y key will delete all planets that are not orbiting a star.

### Changing the Simulation Step
The < and > keys decrease and increase the step size of the simulation respectively. Increasing the step size will make the simulation run faster, but less accurately and vice versa.