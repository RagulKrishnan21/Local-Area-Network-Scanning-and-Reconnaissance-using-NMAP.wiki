# Welcome to the Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP wiki!

## Use the tool NMAP [Command line only] to perform the below task. Run Wireshark in the background and capture only the necessary packets to showcase for the corresponding question.



###  a) Explain the subnet and use the NMAP Command to scan the services for the whole subnet.

A subnet is a logical subdivision of an IP network. It allows you to divide a larger network into smaller, more manageable parts for various purposes such as organization, security. Subnets are defined by subnet masks, which determine the range of IP addresses that belong to the subnet (0-255).

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/6dbb1743-ea0b-4572-b10c-a509edf1dea1)
    
Here, -sV is the service enumeration flag

### b) What is a firewall, and mention its types. Use the NMAP command to detect that a firewall protects the host.

A firewall is a network security device or software application that monitors and controls incoming and outgoing network traffic based on predetermined security rules. It acts as a barrier between a trusted internal network and untrusted external networks, such as the internet, and helps prevent unauthorized access to or from a network while allowing authorized communication.

**Packet Filtering Firewall:** This type of firewall examines packets of data as they pass through the network and filters them based on predetermined criteria such as source and destination IP addresses, port numbers, and protocol types. Packet filtering firewalls are typically fast and efficient but may lack advanced inspection capabilities.


**Proxy Firewall:** A proxy firewall acts as an intermediary between internal clients and external servers. When a client sends a request to access a resource on the internet, the proxy firewall forwards the request on behalf of the client and then retrieves the response. This allows the firewall to inspect and filter both incoming and outgoing traffic at the application layer.


**Web Application Firewall (WAF):** A web application firewall is specifically designed to protect web applications from various types of attacks, including SQL injection, cross-site scripting (XSS), and other web application vulnerabilities.

WAFs operate at the application layer of the OSI model, inspecting HTTP and HTTPS traffic to web servers. They analyze web requests and responses, filtering out malicious or suspicious traffic while allowing legitimate traffic to pass through.


![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/3e30bc9b-1270-4adc-b9b7-5c55fde142d9)

### c) Use the NMAP command to scan a network and determine which devices are running.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/0073ef2f-d029-4902-8b55-05d693f19d37)

### d) What are vertical and horizontal scanning?

Vertical scanning, also known as service scanning, involves scanning a single host for all the open ports and services that are running on it. This approach allows for a detailed analysis of the individual host, including the versions of services running, operating system, and other relevant information.
Horizontal scanning, also known as port scanning, involves scanning multiple hosts for a specific open port or set of ports. This approach allows for a quick overview of the network or hosts that may have a specific service or vulnerability present.

### e) Use the NMAP command to scan multiple hosts. [HINT: Add hosts into a file and scan it].

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/7eead128-6fcf-4812-acf3-bc7422ed253e)

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/f6633237-b500-4a41-8dd4-b7d1f88a8a2b)

### f) Use NMAP commands to export the output in XML format.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/53983093-ef18-4e90-b368-ea91bd6c2a2b)

-oX flag is for getting the output in xml format

Similar flags are oG- grepable and oN-normal txt file

### g) Use the NMAP command to get OS information about a host. 

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/cac68ada-7a90-4af9-abb3-a81db4749527)


![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/01442989-3b75-450c-bc4e-d502cc497b3b)

### h) Explain ping sweeping and Perform ping sweeping using Nmap

Ping Sweeping is a network reconnaissance technique used to determine which IP addresses are alive and responsive on a network.
It involves sending a series of ICMP echo request messages, also known as pings, to a range of IP addresses, usually in a sequential order, to identify which ones are available and can be reached.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/4afc3c3c-4d2b-4ca6-a7bd-8456c50c322e)


## 1. What is a web application firewall? How do you use Nmap to detect a WAF? Perform WAF fingerprint detection using NMAP.

A web application firewall is specifically designed to protect web applications from various types of attacks, including SQL injection, cross-site scripting (XSS), and other web application vulnerabilities.

WAFs operate at the application layer of the OSI model, inspecting HTTP and HTTPS traffic to web servers. They analyze web requests and responses, filtering out malicious or suspicious traffic while allowing legitimate traffic to pass through.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/7aa83d47-1ca5-41ee-ae65-07e43d05c285)


## 2. What is EXIF data? Try to find EXIF data of images on a website using NMAP NSE. 

EXIF (Exchangeable Image File Format) data is a standard for storing metadata in image files.

This metadata can be helpful for users who want to organize and manage their image files, as it provides valuable information about each photo's characteristics and context.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/8c570a8c-00c4-48f5-a69b-26b660147430)

## 3. Use NMAP NSE to find all subdomains of the website.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/52c5d2fe-7bbc-444a-89d9-bc90ba4ae467)


## 4. Perform a vulnerability scan on the target host using NMAP NSE.

For performing this task I used the eternal blue try hack me box.

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/97276577-1723-49a8-aa03-0a21144d02c5)

![image](https://github.com/RagulKrishnan21/Local-Area-Network-Scanning-and-Reconnaissance-using-NMAP/assets/140303514/1dd0333e-09fc-4849-b2fd-004e61edd239)




