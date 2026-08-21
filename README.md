# HTB-write-up-starting-point-FAWN
this is my breif look at the machine 

first let's connect to openvpn using sudo openvpn --config "/mnt/c/filename---- 
                                                                                                                                                                    ok now let's run nmpa on the ip nmap -sV -Ss -p- -oX -w -sC and than wait 
1 alright you might have to look up what does ftp mean well it's file transfer protocol  and it's the first and one of the most important thing's you'll learn 
                                                                                                                                                           note proton offers protected files with transfer features 
2 Now look at you nmap scan and i mean it look for the port that's is running on ftp/file transfer protocol 
                                                                                                                                                                   3 just make sure to ping 
4 what version is on the ftp server 
                                                                                                                                                                    5 if your nmap scan doesn't show the os system of the target than try some other commands like -A -L 
6 anonymous is the username you can use when you are allowed to login as a guest 
                                                                                                                                                                    7 now we are getting into a little networking and burp suite coming into hand when you have to identify the response code 
8 at the end wehave some simple linux commands like ls and CD to find a cat the files and well that's it 
Overall fawn it's mainly a beginner lesson in FTP enumeration and basic file transfer.

A user would learn:

Basic Nmap scanning — identifying open ports and services.
Recognizing FTP — understanding that port 21 commonly indicates FTP.
Service enumeration — figuring out what FTP server/version is running.
Anonymous FTP — checking whether the server permits anonymous login.
FTP commands — basic commands such as: ls cat cd telnet etc 
