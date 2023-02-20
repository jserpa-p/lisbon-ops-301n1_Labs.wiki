# Lab 02

## Part 1: Preparing a Network Environment and Staging Kali Linux
I already had kali linux installed from the previous lab. So I just boot it up and opened nmap.

## Part 2: Port Scanning with Nmap

***Perform a scan to discover all hosts on , without scanning any ports:** nmap -sn scanme.nmap.org > NoPortsScan.txt

***

``


***
***Perform a fast, aggressive scan of the network:** nmap -A -T5 -Pn 192.168.68.109 > FAscan.txt (Changed the target to my Windows, the scanme.nmap.org was giving me some problems)

***


``

***
* **Scan the 1000 most common ports on each host on the network:** - nmap -T5 -Pn --top-ports 1000 192.168.68.109 > 1000ports.txt

***
``
***
* **Perform an intense scan on all hosts on the network:** - nmap -T4 -A -v -Pn 192.168.68.109 > IntenseHostScan.txt

***
``
***
* **Perform a slow, comprehensive scan on all hosts on the network:** - sudo nmap -Pn -sS -sU -T4 -A -v -PE -PS80,443 -PA3389 -PP -PU40125 -PY --source-port 53 --script "default or (discovery and safe)" 192.168.68.109 > SlowComprehensiveScan.txt

## Part 3

# Finished work: https://docs.google.com/document/d/1SM6fEU0liGywWmSuwWCRwZaREdPUsIXHp87x3K9rPO8/edit?usp=sharing