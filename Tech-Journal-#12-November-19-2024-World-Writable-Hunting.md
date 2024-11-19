Kalvin Zachhuber
Professor Paligu
SEC-335
11-19-2024

In this lab, we were tasked mainly with identifying programs owned by root or containing the suid bit, as well as finding world writable files / programs. To identify a file / program owned by root, you can use the **stat** command, and if the numeric value given shown in figure 1 starts with a 4, it is owned by root. 

![image](https://github.com/user-attachments/assets/72660c64-837d-414d-9116-fb2079f5225f)


Using the find command, we can parse through our system to display a number of different things. To find all programs / files owned by root on a system, we can use the command **find / -perm /4000 2>/dev/null**, again this command searches for files containing the 4 for numerical permissions, and searches all directories starting with the root / directory. To find a file with world writable permissions, we alter this command slightly, to instead be **find / -type f -perm /002 2>/dev/null**, this time, we specify the file type, as a file, and change the perm to /002, the numerical permission found in universally writable files. 

Below is a link to my submission document, going further into detail on altering these find commands, and answering the questions for Class Activity 10.1, Permission Vulnerabilities. 

[Submission Document](https://docs.google.com/document/d/1OAVr_w3LShbrZjwQ_PUqi6wwQqduEGVQ3dge54_54nc/edit?usp=sharing)