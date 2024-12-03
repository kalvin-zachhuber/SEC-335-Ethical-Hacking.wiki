Kalvin Zachhuber 
Professor Paligu
SEC-335
12-3-2024

Below are the basics to working with metasploit:

To start metasploit run the command:

 **sudo msfconsole**

FOR RECON

Use nmap to run OS detection, check for open ports, and the services that run on those ports. Using -A yields the most information but it may take slightly longer than -sV or other scans:

**nmap -A [IP_ADDRESS]

FOR VULNERABILITY ANALYSIS

This is the process of searching through the information gathered to find vulnerabilities. Use the ‘search’ metasploit command with different services and their versions to see if there is a matching exploit in metasploit, or search [Exploit-DB](https://www.exploit-db.com/) to look for more vulnerabilities.

**search [KEYWORD]**

![image](https://github.com/user-attachments/assets/adadd646-9cb3-4740-a0c6-c8051c7b24ed)

![image](https://github.com/user-attachments/assets/273d6a66-4b33-49f8-9240-cf0611d7f095)


**use [CVE INDEX NUMBER / PATH TO EXPLOIT]**

![image](https://github.com/user-attachments/assets/b15eea82-7967-4592-aead-c69aece331b8)


FOR EXPLOITATION

With every exploit, there are options to configure. Make sure to set not only the relevant exploit options, but the payload options as well. Listing and setting options is as simple as:

**options**

**set [SETTING_NAME] [VALUE]**

![image](https://github.com/user-attachments/assets/afa9917d-f0a2-417e-9943-ca9195518419)


Than when finished configuring, use:

**exploit**


For a more in depth explanation use my lab document [here](https://docs.google.com/document/d/16hAISY5B9TQSe4OX_3Ooqo-r3hdwmv9WT2vCGtveTg0/edit?usp=sharing) as it contains better examples and usage demonstration. 