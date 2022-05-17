To make our Underwater world more realistic, we decided to add an Underwater Shader. Additionally, we wanted to learn how to program Shaders in Unity.
We first tried to do it on our own, but as we had no previous experience with shader programming, we decided to use a Tutorial from Peer Play [1] as a guideline.


## Implementation
### Creation of the Ground
To create a hilly underwater world, we created a Tesselation Shader. The vertices are offset by a noise in y-direction, which creates the hills. To create the Simplex Noise for the Shader, we used a provided Unity Package by Peer Play. Additionally, the normals are recalculated, so that they don't all face upwards, but match the created terrein. The result can be seen in Figure 1. 
Later on, we decided to use a terrain with a height-map instead of the Plane with the Ground Noise Shader. This has the advantage, that we can place objects on the ground, and have a collider matching the mesh of the terrain, which allows the Boids to move between the hills.  
@Andrea macht das so Sinn?
<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/168790911-43575a11-5e4f-4d68-9ded-d2ca0289cef7.png" height="200"><p align="center">Figure 1 - Noise Ground Shader Results</p></p>

### Underwater Effect
To get the effect of moving water, we added a Post Processing Image Effect. An Image Effect Shader manipulates the position of the pixels. We switch the position in the direction of the generated noise. Using the internal time of the shader, we can create an animated effect. See the animation below for the result.
<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/168798317-6e0acb82-fe7f-464d-9d1b-82203404e04c.gif" height="200"><p align="center">Figure 2 - Underwater Effect</p></p>


### Fog Effect
Next, we created a Depth Effect. For that, we used the Camera Depth Buffer. Depending on the Depth, more or less fog is added. See Figure 3 for the Result.
<p align="center">
<img src="https://user-images.githubusercontent.com/40071882/168799020-86a60c81-1311-4b09-b019-f7524e2f42db.png" height="200"><p align="center">Figure 3 - Fog Effect</p></p>

## References
[1] Peer Play, Underwater World Shaders Tutorial, (Jun. 22, 2018). Accessed: May 17, 2022. [Online Video]. Accessed: May 17, 2022. [Online Video]. Available: https://www.youtube.com/playlist?list=PL3POsQzaCw51Cvlnery3cIabH-YqQtMpa
