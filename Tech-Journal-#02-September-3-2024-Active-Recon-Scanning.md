Kalvin Zachhuber
Professor Paligu
SEC-335
9-3-2024
Second Class

In this class we are learning more about the tools we will be using for active recon scanning, such as nmap. We also discussed the pro's and con's of ping sweeping a network, such as how it is effective and quick for finding machines on a network, but is also noisy and can result in the machine doing the scanning being blocked from the network. If ICMP pings do get blocked in this scenario, the next best method is scanning TCP/UDP ports on a network, resulting in a less noisy but slower scan. Below is a picture describing Nmap and how it is used in instances like this.

![image](https://github.com/user-attachments/assets/cde038df-b815-4012-a05b-f36e99fd52d9)


Nmap switches act as modifiers to the scan being run to provide different forms of information, below is an image of a limited amount of examples of switches possible, more switches can be found on the official Nmap website 

![image](https://github.com/user-attachments/assets/b75bcda2-3d48-42a8-b402-3330f90392dd)


By default when making an Nmap scan, a -sS SYN scan will be run, this scan will initiate a TCP connection, however never completing the three way handshake, meaning the scan will say hello, receive the hello back, but never send back the final acknowledgement; SYN SYN ACK _

This three way handshake can be completed however by running an -sT TCP connect scan, obtaining more information, however being less stealthy than the prior mentioned method. This will take more time to complete, and leave more of a fingerprint behind. 

To run a UDP scan, or -sU, the user must be elevated to root, more details of this type of scan are listed in the image below. 

![image](https://github.com/user-attachments/assets/4067f8df-2f45-465b-93d5-1a0c99e846d0)


Below is an image providing a brief explanation of the different reasons behind using different kinds of nmap scans. 

![image](https://github.com/user-attachments/assets/a8c65845-476d-4f8e-ac75-14527a886021)

[Link](https://docs.google.com/document/d/1RG7mdd63golL8WuoT2uU1MBrA0CFSwtjdzk1VHxGJdw/edit?usp=sharing) to my Submission Document where I go over useful bash scripts used in my Host Discovery activity, with screenshots of bash script used and more

In this activity above, I struggled with formatting the bash scripts into deployable scripts rather than single liners, I was unable to get ranges to parse for things like ip 10.0.5.x-x, as well as minor struggles with sending the outputs of my one liners into a new file. 






 