The Floc App team is one of AguaClara's Apps & Algorithms subteams. Our goal is to create a program that analyzes pictures of suspensions, and counts and measures particles left over after flocculation.

We had two main goals for Spring 2018: get our camera set up, and analyze the images of flocs we obtain from it.

The camera AguaClara uses is the FLIR Spinnaker 1.10 (as pictured)
![](http://www.connectingindustry.com/Data/Images/Image_Bank/35393/flir-blackfly-cs-front-back-gige.JPG)

Image source: http://www.connectingindustry.com/Data/Images/Image_Bank/35393/flir-blackfly-cs-front-back-gige

We spent a couple weeks figuring out how to use this camera, connect it with our computers, and get familiar with its software.

On the software front, we code in Python and used several tutorials from OpenCV to get familiar with image processing in Python. 
A few things we considered were: edge removal, reducing noise, removing out of focus flocs, and sizing and weighing particles.

Here's an example of what our edge removal code produced:
BEFORE:
![](https://raw.githubusercontent.com/AguaClara/floc_app/Development/images/edgeRemoval/Before.png)
AFTER:
![](https://raw.githubusercontent.com/AguaClara/floc_app/Development/images/edgeRemoval/After.png)

Here's what our noise reduction code does:
![](https://raw.githubusercontent.com/AguaClara/floc_app/Development/images/symposium/noise3.png)

In the future, we plan to continue improving our code. We're hoping to properly close flocs in images, and find a way to identify new flocs. 