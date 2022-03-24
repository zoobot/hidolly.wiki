# [Balena Residency 101](https://github.com/balena-io/balena-io/wiki/balena-labs-residency)

## [Live the Balena User Experience](https://github.com/balena-io/balena-io/wiki/Live-the-balena-user-experience)

## Residency intro

During the first month working at Balena there is a one month long residency within the balenaLabs team. 
Choose any IOT project and bring it to fruition! 
The main goal of the project is to do the Balena onboarding process in a fun way. 
The aim of the Residency is to get an MVP IOT project onto balenaHub and a howTo blog post published. 


## Residency Checklist

0) [ ] Go through the Balena masterclasses
1) [ ] Learn how balenaCloud, balenaHub, balenaCli works
2) [x] build a fleet
3) [ ] Decide on a project!!!
4) [x] Use some hardware
5) [x] Research sensors
4) [x] Document steps
5) [ ] Publish MVP 1st round finished software project to fleet
7) [ ] Publish blog post and get feedback

## Masterclasses

- [x] Balena CLI masterclass - a guide to getting started with the balena CLI.
- [x] Balena CLI advanced masterclass - a guide to the advanced features available in balena CLI.
- [x] BalenaOS masterclass - an introduction to balenaOS.
- [x] Balena fleet management masterclass - a guide to managing a fleet with balena.
- [ ] Balena debugging masterclass - a guide to debugging balena device issues.
- [ ] Docker masterclass - a guide covering the basics of Docker.
- [ ] Services masterclass - a guide to developing and deploying services on a balena device.


## Labs residency ideas (In order of personal interest)

### Top Contenders

- [ ] CubeSat to do tree coverage, icecap monitoring, and secret love: solar images [SOHO](https://sohowww.nascom.nasa.gov/data/realtime-images.html) [Parker Probe](https://www.nasa.gov/content/goddard/parker-solar-probe)
- [ ] Ocean water level/elevation high tide tracker buoy
- [ ] Art generator - take a few pictures with camera, do AI mashup with photos and previous paintings
- [ ] Thermal camera skin cancer detector, augmented bathroom mirror, using Edge Impulse
- [ ] low weight RC car string trimmer built using ROScore or something
- [ ] DonkeyCar fleet car (I already have some of the hardware and can go to races near my house to get community input/training)
- [ ] QR code tree inventory scanner for tree planting field work/tree planner coordination (probably better done on the phone)
- [ ] YouTube music player for kids with bluetooth speakers and built-in display (kid loves music but don't want him carrying around ipad constantly. Glue ipad to wall?)

### Other Contenders

- [ ] YouTube music player for kids based off balenaSound (hook it up with the balenaDash?)
- [ ] Pond camera wildlife tracker of animals drinking and fishing for mosquito fish
- [ ] Doorbell arm holding eyeball camera
- [ ] Drone/city wide tree inventory health
- [ ] Thermal camera roof/basement moisture monitor

### Discard pile?

- [x] CubeSat to do tree coverage, icecap monitoring - will take too long for current residency, better scope for long term hack nights

## Exploration

### Art Generator

[Open AI's image generator using GPT2](https://openai.com/blog/image-gpt/#fromlanguagegpttoimagegpt)


### Water Bouy
I kinda wanted to have a bouy by my kid's school so the children can read the tide depth on the fence facing the water.
However, ocean water depth sensors are a known solved issue with tide charts and iphone apps, moon math, and possibly expensive salt water hardened gear. Could there be a cheaper solution?
A common way to gauge tides is via water column attached to a dock with a pressure sensor sensing the difference between atmospheric pressure and using air pressure. This way nothing really gets wet except inside the tube. Somehow this doesn't seem very exciting to me, though its a cool solution. The city bureaucracy involved in mounting something like that at the school is insurmountable currently for my time scope. A depth buoy doplar sonar sensor like on boat depth sensors sounds more interesting. 

[How fish finders and sonar depth sensors work](https://deepersonar.com/us/en_us/how-it-works/how-sonars-work)

[SeaGuardII DCP Wav](https://www.aanderaa.com/acoustic-based-wave)

[Waterproof Ultrasonic Distance Sensors](https://www.youtube.com/watch?v=h6321UBATps)

[Ocean Farming Needs](https://www.aanderaa.com/media/pdfs/mission-water-aquaculture.pdf)

![For the sake of Simplicity](https://imgs.xkcd.com/comics/for_the_sake_of_simplicity.png)

### Make AN Art
Create an art with CLIP and GAN with speech to text input
So far I have just been researching and playing around with various ai's, seeing what's evolved since I last took interest in the field of ai. I am feeling left out of the whole ai field and had a lot of catching up to do!! There's some pretty cool stuff, I really want to use some form of openai's DALL-e.

[mozilla speech to text](https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition)

### Thermal Camera skin cancer detection

[Characterization of thermographic images of skin
cancer lesions using digital image processing](https://iopscience.iop.org/article/10.1088/1742-6596/1221/1/012076/pdf)

### ROS robot trimmer
Have been reading through ROS docs, watching the Balena Happy Hour on ROS, and going through Christian's code.
wondering if I should try ROS2 to compare it with Christian's project on ROS1 or stick with ROS1 so we can add support and sensors to the same code base.

[ROS-core](https://github.com/cristidragomir97/ros-core)

[balena-ros2-foxy-base](https://github.com/balena-io-examples/balena-ros2-foxy-base)

[ROS-AutonomousVehicle](https://github.com/balena-io-examples/ROS-AutonomousVehicle)

### Thermal Camera
Will test one out on the balenaSense image today 

[iio](https://wiki.analog.com/software/linux/docs/iio/iio)

[Balena Sensor Block Git](https://github.com/balenablocks/sensor)

[Balena Sensor Block](https://www.balena.io/blog/balenablocks-in-depth-sensor-and-pulse/)

### Fleet setup

- [x] Flin
- [x] Raspberry Pi Zero W (2)
- [x] Raspberry Pi 4 B

### Sensors/Externals

![Sensors and Gear possibilities aka What I have in the house](https://github.com/zoobot/balena-residency-zoobot/blob/main/assets/IMG_7295.JPG)

- [ ] Raspberry Pi Camera - have not had much luck getting this to work. I think its working on one pi zero but not sure where to look at it because the webrtc and balena cam deploys failed. Wondering if [@rahul-thakoor](https://github.com/rahul-thakoor) is having similar issues as he has a testing thread going on flowdock. [Issue 99](https://github.com/balenalabs/balena-cam/issues/99)
- [ ] MotoZero motor - need driver - I tried an old project with Johnny five driver for this but the library deprecated and fails. Will try Python driver. deprecated code rabbithole.
- [x] Raspberry pi touchscreen display - works great!
- [ ] Thermal Sensor Adafruit MLX90640 55degree/110degree
- [ ] Motion Sensor
- [ ] Ping Sensor
- [ ] IR/Light Sensor
- [ ] (Pressure sensor)(https://www.automationdirect.com/adc/shopping/catalog/process_control_-a-_measurement/pressure_sensors/pressure_transmitters#sort=undefined%20asc&start=0)

### Examples tested

- [x] Setup Edge impulse account to work with birdwatcher
- [x] Deployed balenaSound - nice! Could pair phone and hear youtube music right away!! env variable for url didnt work?
- [x] balenaCam got me in a real rabbit hole since I couldn't get it to work on any devices - python syntax error, deploy failed How to kill a release when deploy from git to UI fails?
- [x] Kerberos.io - fail, didn't have correct hardware - Issues with Raspberry pi zero and php 7 - git issues rabbit hole!!
- [x] have edited balenaDash to serve up some new webpages/sounds. 

## Notes

## Chosen Project: hi-dolly - a speech to text, txt to dalle connector



What I like about this:

Challenges:

The residency has been a great time of research! One of the fantastic things I've learned in my deep internets research is that 70% of the code no longer works. 70% is an overly polite percentage and it is polite to be polite. 

![wisdom_of_the_ancients](https://imgs.xkcd.com/comics/wisdom_of_the_ancients.png)

99% of denvercoder's code libraries that I need to finish my residency was written in [Crystal](https://crystal-lang.org/) and deployed to the first raspberry pi ever made which promptly got run over by an ATV and then hotwired to a hedge clipper battery and on button to get it to power up.

### MVP Goals

### Stretch Goals

## Previous projects

>#status

### Sources of ideas and notes:
[Thanks for the residency template on Ramiro's residency plan](https://github.com/ramirogm/residency01)
