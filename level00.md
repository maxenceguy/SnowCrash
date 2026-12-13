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