In order to have multiple kinds of fishes swim around in a realistic manner, we decided to implement independent swarms. With the given implementation only one swarm is possible. Therefore, we added some logic to be able to create multiple swarms. Each swarm will avoid colliding with boids from the other swarm and the behaviour rules of the boids are only applied using the positions of the boids of the swarm the boid belongs to. See the Figure below for the result.

<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/169291708-84d6d6f4-d213-452d-acd6-8415e6850608.png" height="300"><p align="center">Figure 1 - Independent Swarms </p></p>


