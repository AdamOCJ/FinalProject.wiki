# The Mechanics Of Baseball Pitches
### A Project by Adam O'Connor Jamia

## Overview
In baseball, the pitcher's goal is to throw the ball in an agreed upon area near the batter, called the strike zone, but have the batter be unable to hit the ball with his bat. The way pitcher's attempt to do this is by throwing several different types of pitches that have varying speeds and trajectories. Pitcher's are able to throw these different pitches by altering the grip they have on the ball, changing some of the initial conditions of the baseball's flight. These initial conditions include the lateral velocity, the angular velocity, the rotation angle and the elevation angle. Once these initial conditions are set, several forces change the path of the baseball as it moves away from the pitcher. The main forces at play, and the ones that will be modeled and simulated in this project are gravity, the drag force, the magnus force and the lateral force.

### Gravity
This is he force that makes the ball accelerate down, toward the ground.

### Drag Force
This is caused by the ball traveling through air and feeling a resistance. This causes the lateral velocity to decrease as the ball is slowed down.

### Magnus Force
The Magnus Force is caused by the rotation of the baseball as it travels though air. As the the ball spins while it moves through sir, there is a pressure difference on the two sides of the baseball. The ball moves towards the lower pressure, causing the ball to move perpendicular to both the lateral velocity and the axis of rotation.

### Lateral Force
The Lateral Force is caused by the fact that a baseball is not a perfect sphere, it has stitching. The drag on the smooth side of the ball is greater than that on the stitch side. Therefore, the ball experiences a lateral force in the direction of the exposed stitch. Suppose, now, that the ball is rotating slowly as it moves towards the hitter. As the ball moves forward its orientation changes, and the exposed stitch shifts from side to side, giving rise to a lateral force which also shifts from side to side. This only affects balls that are not rotating very much, as the lateral forces even out if the ball is rotating quickly.

# Goals
The goal for this project is to model and simulate several different types of pitches and alter the initial conditions to find what makes pitches so hard to hit. This will be doen by modeling the forces in three dimensions and keeping track of the position and velocity vectors of a baseball in flight. A Runge Kutta 4th Order with an appropriate step size will be able to accomplish this. Using VPython tools, animations will be created to view the pitches.

### Fastball
![Fastball Horizontal](https://github.com/AdamOCJ/FinalProject/blob/master/fast-hor.png?raw=true)
![Fastball Vertical](https://github.com/AdamOCJ/FinalProject/blob/master/fast-vert.png?raw=true)

[Fastball Isometric View Animation](http://www.glowscript.org/#/user/AdamOCJ/folder/Public/program/Fastball-Iso)
###  Slider
![Slider Horizontal](https://github.com/AdamOCJ/FinalProject/blob/master/slider-hor.png?raw=true)
![Slider Vertical](https://github.com/AdamOCJ/FinalProject/blob/master/slider-vert.png?raw=true)

[Slider Isometric View Animation](http://www.glowscript.org/#/user/AdamOCJ/folder/Public/program/Slider-Iso)

### Curveball
![Curveball Horizontal](https://github.com/AdamOCJ/FinalProject/blob/master/Curve-Hor.png?raw=true)
![Curveball Vertical](https://github.com/AdamOCJ/FinalProject/blob/master/Curve-Vert.png?raw=true)

[Curveball Isometric View Animation](http://www.glowscript.org/#/user/AdamOCJ/folder/Public/program/Curveball-Iso)

### Knuckleball
30 degrees initial axis of rotation

![Knuckleball Horizantal](https://github.com/AdamOCJ/FinalProject/blob/master/Knuckle-Hor.png?raw=true)

20 degrees initial axis of rotation

![Knuckleball Horizantal](https://github.com/AdamOCJ/FinalProject/blob/master/Knuckle-Hor2.png?raw=true)
![Knuckleball Horizantal](https://github.com/AdamOCJ/FinalProject/blob/master/Knuckle-Vert.png?raw=true)