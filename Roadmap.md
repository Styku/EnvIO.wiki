# Roadmap
Simple and concise to-do list to help me keep track of what and when to implement:

 - [x] refactor Device module, subclass sensors
 - [x] implement discrete and w1 input devices:
     - [x] add support for DS18B20 temperature sensor
     - [x] add suport for generic discrete devices (such as MQ2 smoke sensor)
 - [ ] implement discrete and soft-PWM output devices:
     - [ ] add support for passive buzzers
     - [ ] add support for active buzzers
     - [ ] add support for relay modules
 - [x] implement front-end settings panels 
     - [x] adding and configuring input devices
     - [ ] adding and configuring output devices
     - [ ] front-end configurations (hide, label, etc.)
 - [ ] implement "set-up" functionality
     - [ ] check if necessary modules are loaded
     - [ ] configure automatic loading of certain module
     - [ ] enabling 1-wire and setting up w1 pin
 - [ ] implement generic front-end representation for IO devices
 - [ ] control output devices using input devices equations 
     - [ ] implement equation processing engine
     - [ ] make front-end for configuring equations
 - [ ] implement e-mail notifications