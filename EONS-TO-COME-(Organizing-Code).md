8097 = EONS

EONS TO COME = Eight O Nine Seven's Trademarked Original Code Organization Method for Efficiency

EONS TO COME is meant to alleviate code organization problems, the biggest of which is the need for duplicating code. The hope is that its legacy will carry on for eons to come, and yes that is kinda stupid but I still like the acronym.

**Challenge**: You have a red autonomous program and a blue autonomous program. They do pretty much the same thing, but the robot goes left on the red alliance where on the blue alliance it goes right, and vice versa. However, you DON'T want to make 2 different OpModes with nearly identical code. And what if you want many slightly different variations for your autonomous program?

Solution: Inheritance!

Below is a diagram demonstrating a possible way to organize code for the Velocity Vortex game. It looks pretty intuitive, right?

![](/SCHS-Robotics/Software-Wiki/blob/master/Images/softwareOrganization.png)

Here's how to implement it in code, which is funny because we are specifically not using the Java keyword "implements" and instead using the closely related "extends."



Future topics: Basic Encoders (speed vs power, max rpm, zero power behavior), OpenCV, Buttons and SharedPreferences
