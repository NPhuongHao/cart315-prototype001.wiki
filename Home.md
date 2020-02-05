## **Design Question:** Player will drag not just themselves but another useless object along with them on a difficult platform level.

### Questions for surveys:

* How do you find the gaming experience in general? --> Very difficult, but the fact that it's annoying and easy to fail that it becomes interesting. 

* Is the 3rd person character necessary, or is it sufficient to focus on the box? --> Can be interesting to try out, but not necessary.

* Should the camera view also be rotatable --> Yes. However, adding a rotatable camera will mess up the player character's movements while on the moving platform.

* What do you think of the scale of the platforms? --> It adds up to the difficulty. The "doughnut" platforms should be more flat or concave for an introductory level, in order to prevent the box from falling.


--------------------------------------------------------------------------------------------------------------------
### Design questions, playtesting and troubleshooting notes:

* **How to move both the player and the rigid body object on moving platforms?** --> The currently used solution is to make the player character and the rigid body children of the platform object upon contact, then release upon exiting. It is short and convenient, but not flexible. Scale inheritance and the player character's movement are two prominent issues. For scale inheritance, the solution was to create an empty object with scale (1, 1, 1) as a parent and assign the orbiting script with them. As for the player character's movement on moving platforms, the rotatable camera had to be sacrificed for a simpler system in order to keep the movements' consistency.

* **Has anyone beaten the game?** --> Many came close, but no. Perhaps for the sake of quicker playtesting in the future, more platforms with bigger scale and flatter surface should be implemented.

* **Can you tell if you lose or win?** --> There is currently no script for tracking the box's movement nor winning conditions, so the player can totally abandon the box and reach the end alone. However, the persistence of the playtesters did not make this issue much of a problem.

* **Should the "charge" be a box or a sphere?** --> A sphere is easier to roll around, but its momentum is hard to control. A box right now is fun and challenging, but a sphere with very high friction is worth to try. (There is a question on whether or not a sphere will work on the "doughnut" platforms at all since the surface is convex.)

* **It would be better if the player character can jump back up** --> Definitely, but the current region detector on the moving platforms was set quite high to prevent jumping glitch. Moving these platforms too close together would create problems when the player character moves from one moving platform to another.


--------------------------------------------------------------------------------------------------------------------
### Resources and references:
* How to create orbiting movement: https://www.youtube.com/watch?v=3PHc6vEckvc
* How to create moving platforms: https://www.youtube.com/watch?v=rO19dA2jksk
* How to create a camera that follows 3rd person player character: https://answers.unity.com/questions/1077171/how-to-make-camera-follow-player-position-and-rota.html
* Image resource: https://images.app.goo.gl/3L33wwrYMNKwVULy6
