Kalvin Zachhuber
Professor Paligu
10-8-2024
SEC-335

In this weeks lab, we were given a web site containing a number of descriptions of users that we would be scraping in order to gain information about said users, to than make educated guesses on their possible passwords. We did so using a number of different commands, I chose to use CEWL to scrape the website and create a wordlist for each of my users, which I then filtered by words starting with a capital letter to sort out Proper Nouns. After this, we used RSMangler to take my new small word list of roughly 4-5 unique words and create a new mangled wordlist of 1000-3000 words, we also specified the size of the passwords using the options: -m 9 -x 12 for a minimum and maximum. These wordlists were used in turn with the Hydra command to brute force guess the http web login, as well as the ssh password of four users. 

[Link](https://docs.google.com/document/d/1KtoW47hmUGzj_RzihgkxoMqUYNXdhyzTFI0A4UWcAKA/edit?usp=sharing) to my submission document containing syntax and a walkthrough of the lab

[Link](https://champlain.instructure.com/courses/2276622/assignments/35215844) to my lab document providing instruction and small hints on how to do the lab / use certain commands

[Link](https://www.kali.org/tools/cewl/) to the manual page I used to research the Cewl command, providing insight on options and command structuring

[Link](https://www.kali.org/tools/rsmangler/) to the manual page I used to research the RSmangler command, providing insight on options and command structuring

Reflection Included on bottom of lab document.