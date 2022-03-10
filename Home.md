# [Balena Residency 101](https://github.com/balena-io/balena-io/wiki/balena-labs-residency)

## [Live the Balena User Experience](https://github.com/balena-io/balena-io/wiki/Live-the-balena-user-experience)

## Residency intro

During the first month working at Balena there is a one month long residency within the balenaLabs team. 
Choose any IOT project and bring it to fruition! 
The main goal of the project is to do the Balena onboarding process in a fun way. 
The aim of the Residency is to get an MVP IOT project onto balenaHub and a howTo blog post published. 


## Residency Checklist
0) [ ] Decide on a project!!!
1) [ ] Work on a project that is interesting to me (Would be nice to figure out a project for global warming issues)
2) [ ] Learn how balenaCloud, balenaHub, balenaCli, works - Go through the Balena masterclasses, build a fleet
3) [ ] Publish MVP 1st round finished software project to fleet
4) [ ] Use some hardware
5) [ ] Publish blog post and get feedback

## Labs residency ideas (In order of personal interest)

### Top Contenders

- [ ] CubeSat to do tree coverage, icecap monitoring
- [ ] Ocean water level/elevation high tide tracker buoy
- [ ] Art generator
- [ ] Thermal camera skin cancer detector, augmented bathroom mirror, using Edge Impulse
- [ ] low weight robot string trimmer built using ROScore (Christian?)
- [ ] DonkeyCar fleet car (I already have some of the hardware and can go to races near my house to get community input/training)
- [ ] QR code tree inventory scanner for tree planting field work/tree planner coordination (probably better done on the phone)
- [ ] YouTube music player for kids with bluetooth speakers and built-in display (kid loves music but don't want him carrying around ipad constantly. Glue ipad to wall?)

### Other Contenders

- [ ] YouTube music player for kids based off balenaSound (hook it up with the balenaDash?)
- [ ] Pond camera wildlife tracker of animals drinking and fishing for mosquito fish
- [ ] Doorbell arm holding eyeball camera
- [ ] Drone/city wide tree inventory health
- [ ] Thermal camera roof/basement moisture monitor

## Masterclasses

- [x] Balena CLI masterclass - a guide to getting started with the balena CLI.
- [x] Balena CLI advanced masterclass - a guide to the advanced features available in balena CLI.
- [x] BalenaOS masterclass - an introduction to balenaOS.
- [x] Balena fleet management masterclass - a guide to managing a fleet with balena.
- [ ] Balena debugging masterclass - a guide to debugging balena device issues.
- [ ] Docker masterclass - a guide covering the basics of Docker.
- [ ] Services masterclass - a guide to developing and deploying services on a balena device.

## Exploration

### Water Bouy
Ocean water depth sensors are a known solved issue with tide charts and iphone apps, moon math, and expensive salt water hardened water tube pressure sensors and doplar sonar sensors for boats. Not sure I want to go down this path except that there seems nothing cheap?

[SeaGuardII DCP Wav](https://www.aanderaa.com/acoustic-based-wave)

[Waterproof Ultrasonic Distance Sensors](https://www.youtube.com/watch?v=h6321UBATps)

[Ocean Farming Needs](https://www.aanderaa.com/media/pdfs/mission-water-aquaculture.pdf)

![For the sake of Simplicity](https://imgs.xkcd.com/comics/for_the_sake_of_simplicity.png)

### ROS robot trimmer
Have been reading through ROS docs, watching the Balena Happy Hour on ROS, and going through Christian's code.

### ROS robot trimmer
Have been reading through ROS docs, watching the Balena Happy Hour on ROS, and going through Christian's code.
wondering if I should try ROS2 to compare it with Christian's project on ROS1 or stick with ROS1 so we can add support and sensors to the same code base.

[ROS-core](https://github.com/cristidragomir97/ros-core)

[balena-ros2-foxy-base](https://github.com/balena-io-examples/balena-ros2-foxy-base)

[ROS-AutonomousVehicle](https://github.com/balena-io-examples/ROS-AutonomousVehicle)

### Thermal Camera
Will test one out on the balenaSense image today

### Fleet setup

- [x] Flin
- [x] Raspberry Pi Zero W (2)
- [x] Raspberry Pi 4 B

### Sensors/Externals

![Sensors and Gear possibilities aka What I have in the house](https://github.com/zoobot/balena-residency-zoobot/blob/main/assets/IMG_7295.JPG)

- [ ] Raspberry Pi Camera - have not had much luck getting this to work. I think its working on one pi zero but not sure where to look at it because the webrtc and balena cam deploys failed. Wondering if [@rahul-thakoor](https://github.com/rahul-thakoor) is having similar issues as he has a testing thread going on flowdock. [Issue 99](https://github.com/balenalabs/balena-cam/issues/99)
- [ ] MotoZero motor - need driver - I tried an old project with Johnny five driver for this but the library deprecated and fails. Will try Python driver.
- [x] Raspberry pi touchscreen display - works great!
- [ ] Thermal Sensor Adafruit MLX90640 55degree/110degree
- [ ] Motion Sensor
- [ ] Ping Sensor
- [ ] IR/Light Sensor

### Examples tested

- [x] Setup Edge impulse account to work with birdwatcher
- [x] Deployed balenaSound - nice! Could pair phone and hear youtube music right away!! env variable for url didnt work?
- [x] balenaCam got me in a real rabbit hole since I couldn't get it to work on any devices - python syntax error, deploy failed How to kill a release when deploy from git to UI fails?
- [x] Kerberos.io - fail, didn't have correct hardware - Issues with Raspberry pi zero and php 7 - git issues rabbit hole!!
- [x] have edited balenaDash to serve up some new webpages/sounds. 


## Notes


## Chosen Project

What I like about this:

Challenges:

### MVP Goals

### Stretch Goals

## Previous projects

>#status

### Sources of ideas and notes:
[Thanks for the residency template on Ramiro's residency plan](https://github.com/ramirogm/residency01)
