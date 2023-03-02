# Part 1 - Staging

In the image we can see the network topology with noted specifications:


# Part 2 - Configure BGP Routing

* **First Step:** Set up loopback address

1. Select router;
2. Select CLI;
3. configure terminal;
4. int loopback0;
5. ip address [loopback address][address];
6. no shutdown;
7. Repeat for the other router;
8. sh ru (to verify);

* **Second Step:** BGP Assignment

1. Select router;
2. Select CLI;
3. configure terminal;
4. router bgp [remote as];
5. neighbor [neighbor router address] remote-as [neighbor remote as address];
6. network [loopback0 address] mask [];
7. network [network (.0)] mask [];
8. no synchronization;


# Part 3 - Routing Tables

* Router command - 'show ip route'

* PC command (command prompt) - 'netstat -r'


# Part 4 - Topology

