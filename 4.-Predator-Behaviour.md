To have a more realistic and dynamic environment, we decided to move the threats around. Specifically, we decided to turn them into sharks and let them swim around. 

# Predator Movement
We decided to move them reusing parts of the Boid Behaviour. Our predators are no flock animals, so we removed the Boid rules of separation, cohesion and alignment. We kept the Collision Avoidance rule. This results in a predator moving fluently around. Additionally, we added a collision detection between the predator and the boid, if they are colliding the Boid is eaten, therefore we destroy it.

<a align="center" href="https://user-images.githubusercontent.com/40071882/168817047-9b09f4ba-e3f9-445b-8182-742d5d0c94c3.mp4">
<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/168817598-99b6c2b6-9988-4e52-ae01-eaae1073d3d6.png" height="300"><p align="center">Video 1 - Predator Movement</p></p></a>

# Predator Model and Animation - Shark

We found a great shark 3D model with animations [1], We added it to the scene, and added the swimming animation using an Animation controller. Additionally, we play a bite animation, if the shark's mouth collides with a Boid. See Video 2 for results.

<a align="center" href="https://user-images.githubusercontent.com/40071882/168823253-5d2d8ab9-72da-4987-a9fb-84f9e383e510.mp4">
<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/168823150-d20ad0ca-5a76-4319-883a-cd5d7a8dcb97.png" height="300"><p align="center">Video 2 - Predator Model and Animation</p></p></a>



# References 
[1] Swimming Shark - Download Free 3D model by AIUM2 (@alfredonicolas). Accessed: May 2, 2022. [Online Video]. Available: https://sketchfab.com/models/70b107e982d44869839197124c1728b0/embed?autostart=1
