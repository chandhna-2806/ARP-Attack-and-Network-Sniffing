# ARP-Attack-and-Network-Sniffing
# Explore Network Sniffing and ARP Attacks

# AIM:

To explore network sniffing and ARP Attacks

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:


### Step 3:
Open terminal and try execute some kali linux commands

## ARP Attacks:  
ARP spoofing: A hacker sends fake ARP packets that link an attacker's MAC address with an IP of a computer already on the LAN. 
Boot kali and Windows7 virtual machines.
In windows 7 give the command arp -a
## OUTPUT:

![ex04-ss1](img/ss1.png)

From kali linux issue the command :
sudo arpspoof -i eth0 -t <target system> <gateway>
## OUTPUT:

![ex04-ss2](img/ss2.png)
 dsniff:

![ex04-ss3](img/ss3.png)




In Metasploit open the ftp console as below. Also you can try other ftp websites ftp.vim.org
## OUTPUT:

![ex04-ss4](img/ss4.png)


In Kali issue the following commands:
sudo dsnifff
## OUTPUT:

![ex04-ss5](img/ss5.png)

![ex04-ss6](img/ss6.jpeg)
Invoke the wireshark and examine the various menus  and controls of the tool:

![ex04-ss7](img/ss7.jpeg)
![ex04-ss8](img/ss8.jpeg)
![ex04-ss9](img/ss9.png)
## RESULT:
The kali linux tools for ARP Attack and Network Sniffing were identified successfully
