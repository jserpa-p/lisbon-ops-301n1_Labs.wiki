# Part 1: Server Shopping



# Part 2: Server Deployment

I created a Windows Server in the Virtual Box.
Windows Server Specifications:
* CPU - 1 CPU
* RAM - 2048MB
* Storage Allocations - Connected to the SATA Port 1 there is a WindowsServer.iso (image)


# Part 3: Network Connectivity
### Virtually plug the Windows Server VM into the pfSense VM. This should be the same LAN subnet as your Windows 10 PC

### Assign the VM a static IP using DHCP reservation on your pfSense VM

**DHCP range** - From: 192.168.1.10  To: 192.168.1.245
**Reserved IP you’ve allocated for the Windows Server** - 192.168.1.11, I chose this IP because, for example, I defined that from .11 to .20 are the servers, for the machines they are from .2 to .10, etc.
**IP of Windows 10 VM** - 192.168.1.4, As I said in the previous awnser the reason for the chosen IP is for organization pourposes. If I divide the IPs into groups it will be easier to identify and to apply some rule, Scalability.

### Connectivity from Windows Server to Windows 10

### Disable enhanced security feature on Internet Explorer in Windows Server

### Verify internet connectivity on Windows Server using its Internet Explorer/Edge browser


# Part 4: Updates



# Part 5: Topology

https://docs.google.com/document/d/1r2zMkJNPvZ_hOUXjPMHX10TQ7qI7vdcg4enZYnURWYg/edit?usp=sharing























