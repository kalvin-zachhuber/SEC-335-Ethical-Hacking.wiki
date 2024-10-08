Kalvin Zachhuber
Professor Paligu
10-8-2024
SEC-335

In this lab we used a few different tools in order to get password hashes from the /etc/passwd and /etc/shadow files, use unshadow to make a file that john the ripper can manipulate and decipher, and how different tools like hashcat can do this more efficiently. Below are useful links.

[Link](https://champlain.instructure.com/courses/2276622/assignments/35248902?module_item_id=110529595) to my lab document providing instruction on how to move forward through most of this lab

[Link ](https://docs.google.com/document/d/1JQ1D-WDDYIjB1WNwju8BqYm3mdcRJETrDHgKbAqMx-I/edit?usp=sharing) to my submission document with how I solved the problems posed in the lab doc

**How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash? Some lines don't even have a hash.**

We started this lab by logging in on the pippin account which possess' admin privilege's, after doing so and sudo-ing into the root, I was able to get the /etc/passwd and /etc/shadow file off of the 10.0.5.21 server and onto my kali machine using an SCP command. We used the tail command to print off the last three in each of these two directories / files, and this could be extended to rather than grabbing the last three, to grab shadow accounts possessing a hash.

**The format of the shadow file, with emphasis on username, algorithm, salt and hash.**

![image](https://github.com/user-attachments/assets/bb89812c-75cd-460a-b59e-e425bac3e26d)

As seen in the image above, this is the default formatting of the shadow file. It starts with the name of the user, seen as galadriel, followed by a colon, and the signifier of which algorithm is being used. As it is $6$, we can research which algorithm starts with $6$, and find out it is SHA_512. Following this is the rounds, or iterations used by SHA_512, then the salt, highlighted in yellow, and the hash highlighted in blue.

**The use of unshadow**

![image](https://github.com/user-attachments/assets/49fa25d5-aaaa-4a0b-9c4c-3887b9198a92)

As seen in the image above, we take our two files, the first containing etc/passwd and the second containing etc/shadow, and put the output into the file that will be analyzed in the next steps, either with hashcat or john the ripper. 

**Cracking with john**

![image](https://github.com/user-attachments/assets/21dd0b4e-a069-40db-b39d-028103e8da96)

As seen above, we pass the file into john the ripper using the **john** command, give it a wordlist to check against, and allow it to run its course. Using a smaller wordlist will be much less time consuming, but after trying many smaller wordlists I ended up just using the rockyou.txt wordlist, which cracked all three hashes for me. 

**Cracking with hashcat**

![image](https://github.com/user-attachments/assets/d006d466-fec2-43a2-ad8d-bcc98ca52691)

The hashcat syntax is quite a bit different, with options being necessary to specify which form of hash is being cracked, seen in -m 1800, -a 0 specifying that we will be supplying a wordlist for the attack, and -o putting the output into our cracked.txt file. We then pass it the same file we made with unshadow, and small.txt would be our wordlist in this case. Hashcat does provide a lot more information during and after the crack.

**Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program. Find a good reference that relates the code in the shadow file ($ or other) to the algorithm.** 

[Link](https://www.cyberciti.biz/faq/understanding-etcshadow-file/) to that.

**Reflection**

This lab went very smoothly! Learning how hashing works and how passwords are stored makes things such as password generators a bit more understandable for me. Thumbs up all around.
