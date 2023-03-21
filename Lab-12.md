# Part 1: DNS

### Activate the DNS role on Windows Server using Server Manager

### Point the network hosts as my DNS server. Configure pfSense to assign the DNS server for LAN hosts to use this Windows Server’s IP address if possible; otherwise, manually assign DNS server IP via the Windows Server/Windows 10 network adapter settings

### Verify that all devices have working DNS through Windows Server and can browse the internet

### Create a new forward lookup that causes http://admin.globexpower.com to resolve as the IP address of pfSense

# Part 2: Active Directory

1. Install Active Directory Domain Services
2. Promote this server to a Domain Controller
3. Add a new forest and create a local domain using corp.globexpower.com as the root domain name
4. Set a DSRM password (Corp12!)
5. Set the NetBIOS name to CORP


# Part 3: BgInfo

1. On Windows Server VM, download and install BgInfo from Microsoft Sysinternals
2. Run BgInfo and configure it to your liking
3. Set BgInfo to automatically run on login


# Part 4: Topology


with images: https://docs.google.com/document/d/1MoP-4kKcZG5Sg75veCBRSwk9ZYcQzSa5isyMltsxzK4/edit?usp=sharing






