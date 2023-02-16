# **Lab 01**

## Objectives
* Using Wireshark on Kali Linux, create a PCAP file consisting of an HTTP GET request to the CERN website.
* In Wireshark, filter your view to only HTTP traffic from Kali to this site.
* Perform an analysis of both the TCP and HTTP traffic.
* Export the capture as a PCAP file.

## Task 1
In this part it is required to deploy the Kali Linux.
Firstly, I installed the Virtual Box. Then I downloaded the Kali Linux pre-built for virtual box an setted it up.
With special attention to the internet connectivity.

## Task 2
The main purpose of this task is to perform a live capture of my ethernet device.

### Steps:
* Deploy wireshark
* Select the network adapter - eth0
* Start the capture
* Search for http://info.cern.ch/ in the browser
* Filter for http and find the HTTP GET request
* Halt the capture and see the HTTP GET request in light green which confirms that is a HTTP traffic

There are many colors and each one of them is to distinguish different traffic.

## Task 3
Now I'll have to analyse the TCP segments.
* There are 3 segments: SYN, SYN/ACK, ACK.
* The lenght of each of these segments is 0 because they only have header content.

* The receiver is typically ACKing 480 bits of data

## Task 4
* Firstly I have to locate HTTP traffic from source Kali Linux to destination CERN. So, the source port has to be 80.
* Then locate the GET method
* Common HTTP headers:
1. Host - info.cern.ch
2. User-Agent - Mozilla/5.0 (X11; Linux x86_64; rv:102.0) Gecko/20100101 Firefox/102.0
3. Accept - text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
4. Accept-Language: en-US,en;q=0.5
5. Accept-Encoding: gzip, deflate

## Task 5
