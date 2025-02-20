This is the first step after the installation and setup. I am using Tryhackme and focusing on Linux privilege escalation.
# what is privilege escalation?
PE basically means going from lower permission level to the highest permission level (root). Simply, it means to gain access to those files, accounts or shells which you are not supposed to get with your limited permissions. 

PE starts with enumerating the targeted machines. so the question that comes to mind, what is Enumeration?
Enumeration is the first step to gain access to any system. It basically means getting the necessary information about the system and check for loopholes.
There are few basic commands in Linux that can help to gain information about system.

1. **hostname**: It will return the hostname of targeted machine. You can change the hostname of a system by modifying the entries in /etc/hostname file but sometimes it can give more valuable information like the server role in an organization based on its name like production, staging and so on.
2. **uname -a**: This command will give you information about running kernel version. This can be useful while searching for any potential vulnerabilities based on kernel version.
3. **/proc/version**: The proc file system on linux is useful and it gives information about the processes on linux. This command is visible on almost all flavours of linux. /proc/version gives you info about Kernel version and additional information like compilers like gcc are installed or not.
4. **/etc/issue**: This file again gives you information about the operating system. Though, all the files containing system information can be customized or modified but its good to have a look on these. 
5. **ps command**: ps command will give you all the information about running process on linux including the terminal, CPU utilization, PID and so on.
_ps -a :- to check for all process_
_ps -axfj-- view process tree._
6. **env**: env command will show environmental variable . The **PATH** variable may have a compiler or a scripting language (e.g. Python) that could be used to run code on the target system or leveraged for privilege escalation.
7. **sudo -l**: The targeted machine may allow some user to run some commands with root privileges. sudo -l command will help you to check the list of commands that you can run with root privileges. 
8. **ls**: ls command will help you to list all files, directories across system. There are few options for this command. 
_ls -l_ it will show the long list.
_ls -lrt_ it will show you the list with the permissions owner info all files and directories
_ls -la_ it will display the long list including the hidden files in that directories. hidden files are represented with .. in front of file name. 
9. **id**: id command is used to get information about any user on Linux machines. 
10. **/etc/passwd**: display the information about user's password, their group and the shells they are allowed to work on. 
11. **history**: history command will give you a list of commands already being executed on server, and sometimes can display username or password as well.
12. **ifconfig**: this will give you information about ip address, ethernet ports, network interfaces and so on.
13. **ip route**: ip route will give the information for all the available routes on the server.



