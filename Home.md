# Orbit Simulation

This project is a 2D orbital mechanics simulation that attempts to simulate N-body simulations through continuous iterations by using Cowell's method, where acceleration is calculated for each body based on its attraction to other bodies, and this is used as a basis to calculate the velocity and position vectors. The inputted information is the mass of all bodies, their positions, and velocities. The outputs are the orbital path and the changes in velocity, position, and acceleration. Shown below is a basic orbital system with two planets and a comet orbiting around a star.

<a href="http://imgur.com/PO9oZya"><img src="http://i.imgur.com/PO9oZya.png" title="source: imgur.com" /></a>

## Controls

### Creating New Bodies
New planets are added using left click and new stars with right click. Clicking and dragging will give the orbital body a velocity in the opposite direction like a slingshot. This also displays a orbit path prediction.
### Focus
At the beginning of the simulation, the first body is the focused body and in the center of the frame. The focus can be changed with the N key to go to the next body or with the Control key to go to the nearest body to the mouse cursor.
### Movement
The focused body can be moved by the user using the arrow keys. The physics still applies to the body while it is being controlled, but the user can add velocity to it in the four directions. This may mean that other forces such as gravity and momentum are too large to be overridden by the user.