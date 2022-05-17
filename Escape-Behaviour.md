
To make the Boid Simulation more dynamic and lifelike, we decided that we wanted to add an Escape Behaviour if a Boid detects a Threat. 

## Related work
Delgado-Mata et. al. [1] extended Reynolds' Boid algorithm to integrate the effects of fear. Each Boid can "feel" emotions, which will affect its decision making. Additionally, the emotion is communicated through virtual pheromones, so that the flocking behaviour is affected. Therefore the Flocking behaviour algorithm from Reynold is extended with the additional rule for escape (see Figure 1). The fear factor influences the cohesion and escape rules, therefore the boids try to stay close to each other and escape the threat. 
<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/168551297-533547c9-0c42-43f0-a588-401f4371e9ea.png" height="300"><p align="center">Figure 1 - Influences of the Fear factor on the Flocking Behaviour (from [1])</p></p>


## Our Implementation
We implemented a simplified version of Delgado-Mata et. al. proposed implementation. Through raycasting, each boid, can detect threats around it. Depending on the distance to the threat, the fear is calculated. Additionally, the fear of the nearby Boids is added. We simply add the fear of the nearby perceived Flockmates, and don't use virtual pheromones like Delgado-Mata et. al.  
If a threat is detected, the Boid will steer away from the threat with an increased speed. If a collision and a threat are detected, the boid will not directly steer away from the threat, but will choose a direction, which avoids both the collision and the threat.  
Click the image below to see a video demonstration.

[![Threat Escape Demo](https://user-images.githubusercontent.com/40071882/168806972-aa51e5a8-2047-4150-ac8c-d97d63203b27.png)](https://user-images.githubusercontent.com/40071882/168806753-8f5aca99-6a5c-44ad-a525-3805613739bd.mp4)









## References
[1] C. Delgado-Mata, J. I. Martinez, S. Bee, R. Ruiz-Rodarte, and R. Aylett, “On the Use of Virtual Animals with Artificial Fear in Virtual Environments,” New Gener. Comput., vol. 25, no. 2, pp. 145–169, Feb. 2007, doi: 10.1007/s00354-007-0009-5.
