Welcome to the VoiceControlled-helper-bot wiki!

## Motivation

This Project was an outcome of my attempt to Motivate my 12 year old cousin towards Robotics. He is quite curious about knowing how things work and always tries to attempt at implementing them.So I came up with an idea for a perfect gift for the engineer inside him. I decided to gift him various parts which are required to start with basic robotics projects. But to do justice to his curiosity and enthusiasm, I gifted him these parts not separately but as a part of a small DIY project.

## The Project

To make the learning interesting and exciting, I made a DIY(Do It Yourself) project on differential drive which can be controlled by our voice. I made various chambers in the car for putting different parts so that the project is modular and simple. I designed the project in such a way that when he tries to inquire about the working of the project, he can easily take out a part at a time and learn about it and its application in the project. 
The main issue I faced was that I wanted the drive to be wireless but the power source which is used normally for these purposes (Lithium Polymer Battery) needs proper handling which I cannot expect from a 12 year old. So I finally decided to use a NiMH(Nickel Metal Hydride) battery to power the motors and 4 of 1.24 V AA dry cell (which is normally used in toys) for powering Arduino.
My aim in deigning this project was to help a kid engineer get acquainted to the basic actuators and micro controllers used for various robotics projects. So to make the project simple and more interesting, I used an android phone for voice control. As the phone already has a microphone, I made a simple app usng [MIT APP Inventor](http://appinventor.mit.edu/explore/#) to detect voice from the phone's microphone and send corresponding commands to Arduino via bluetooth. 

## Components

The following components were used by me to implement the project :- 
* 1xArduino UNO
* 2xDC motors(Plastic Gear)
* 1x9V NiMH Battery
* 4*1.24V AA cell
* 1xMotor Driver(L293D)
* 1xCastor Wheel
* 1XAndroid Phone for voice control
* 1xBluetooth Module(HC-05)

### Additional Features for Development

My aim was to enhance my cousin's ability to realize his treasure of innovations through one more tool - Robotics and enhance his curiosity. As a further step, I sent him pictures of individual components used in the project and tagged each picture with the name of the component and some links about the basic working and applications of the component. This last step is very important for him to realize the world of robotics and the how complex things could be achieved using it. 
> UPDATE : Wireless Gesture control and RC control is also added to the features. Please check corresponding Repositories for the code.

> Note: This project is a DIY project for the purpose of motivating kid engineers and helping them get acquainted to the world of robotics. Any suggestion to improve the implementation of the project or otherwise, which can help enhance the purpose is welcome. 

