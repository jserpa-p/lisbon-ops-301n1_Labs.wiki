# **Lab 03**

## Objectives
* Part 1: Build the network and configure basic device settings
* Part 2: Create VLANs and assign switch ports to the appropriate VLAN.
* Part 3: Configure an 802.1Q trunk between the switches.
* Part 4: Delete the VLAN database.

## Task 1: Build the network and configure basic device settings.
image
1. Find a build the devices as were asked
2. Configure the devices as in the Addressing Table
table

## Task 2:  Create VLANs and assign switch ports
* In this part I created VLANs on the switches one for the students and one for the faculty.
* I also had to assign IP addresses to the VLANs which I did in a few steps:
> 1. Select the switch
> 2. Go to CLI
> 3. enable (to show SWITCH#)
> 4. configure terminal
> 5. interface vlan [number]
> 6. ip address [address] [mask]

## Task 3: Configure an 802.1Q Trunk between the switches
In this part I basically had to configure in the F0/1 on both Switches to initiate trunking.
