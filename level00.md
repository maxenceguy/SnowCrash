#level00

We are at the /home. Objective is to read /home/flag00/.flag
This flag is the *password* of level1.

```
    level00@snowcrash:~$ pwd
    /home/level00
```
Check if you are in the home.


```
    level00@snowcrash:~$ ls -la
    total 32
    drwxr-x---  3 level00 level00 4096 Dec 13 21:34 .
    drwxr-xr-x 37 root    root    4096 Jun  9  2026 ..
    -rw-------  1 level00 level00  493 Dec 13 21:34 .bash_history
    -rw-r--r--  1 level00 level00  220 Mar 31  2024 .bash_logout
    -rw-r--r--  1 level00 level00 3771 Mar 31  2024 .bashrc
    drwx------  2 level00 level00 4096 Dec 13 21:07 .cache
    -rw-r--r--  1 level00 level00  807 Mar 31  2024 .profile
    -r--r--r--  1 level00 level00   66 Jun  9  2026 README
```
List all files, hidden files too. -l display rights and owners.

```
    level00@snowcrash:~$ cat README
    Hiro Protagonist. Last of the freelance hackers. Or so he thinks.
```
This is not the flag but it get the name o fthe program you should find, hiro.

```
    level00@snowcrash:~$ find / -user flag00 2>/dev/null
    /home/flag00
    /opt/snowcrash/level00/hiro
```
Search from / all flag00 iterations. 
**/home/flag00**: no permissions
**/opt/snowcrash/level00/hiro**: a program. we can use it

```
    level00@snowcrash:~$ ls -l /opt/snowcrash/level00/hiro
    -r-sr-x--- 1 flag00 level00 27112 Jun  9  2026 /opt/snowcrash/level00/hiro
```
The 's' of owner means 'setduid': run with *flag00** rights. That's why he can access the flag. 

```
    level00@snowcrash:~$ /opt/snowcrash/level00/hiro
    [*] Checking credentials...
    [*] Access granted — welcome, flag00
    flag00@snowcrash:~$ 
```
We access to the flag00 part.

```
    flag00@snowcrash:~$ id
    uid=3000(flag00) gid=3000(flag00) groups=3000(flag00)
    flag00@snowcrash:~$ ls
    total 12
    drwxr-x--- 2 flag00 flag00 4096 Jan  1 00:00 .
    drwxr-xr-x 22 root   root   4096 Jan  1 00:00 ..
    -r-------- 1 flag00 flag00   32 Jan  1 00:00 .flag
    -rwsr-x--- 1 flag00 level00  12288 Jan  1 00:00 hiro
    flag00@snowcrash:~$ cat .flag	
    cat: permission denied
```
Try to read but cat is always per;ission denied, it s not a real shell. So exit.

```
    level00@snowcrash:~$ readelf -S /opt/snowcrash/level00/hiro
    There are 32 section headers, starting at offset 0x61e8:

    Section Headers:
    ...
    [19] .flag_data        PROGBITS         0000000000004640  00004640
       000000000000001b  0000000000000000   A       0     0     16
    ...
```
readlf read a binary ELF, display struct without runing it.
-S : list sections.
We find the section .flag_data


```
    level00@snowcrash:~$ objdump -s -j .flag_data /opt/snowcrash/level00/hiro

    /opt/snowcrash/level00/hiro:     file format elf64-x86-64

    Contents of section .flag_data:
    4640 66326176 35696c30 32707561 6e6f376e  f2av5il02puano7n
    4650 61616636 61646166 336100             aaf6adaf3a.
```
objdump : read the file, extract content
-s: display section bytes into hex at left, text at right, so split them.
-j: limite to the argument section (.flag_00)
Display this section in hexa, the text at right is the flag : **f2av5il02puano7naaf6adaf3a**


## Check validity 
```
    exit
    ssh level01@<vm-id> -p 4242
```
Enter the flag at password. If the prompt *level01@snowcrash:~$* should be displayed.