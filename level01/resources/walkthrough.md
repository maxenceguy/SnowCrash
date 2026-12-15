# Level01 → Level02

## Goal
Read `flag01`'s flag, which becomes the password for `level02`.

## 1. Recon
```
whoami            # level01
cat README        # "Gargoyles never stop collecting."  (theme: surveillance)
find / -user flag01 2>/dev/null
# /proc/735...                         <-- a PROCESS belongs to flag01
# /home/flag01                         <-- no access
# /sys/fs/cgroup/.../gargoyle.service  <-- a "gargoyle" service
```
Key hint: flag01 owns a **running process** (/proc/735), not just files.

## 2. The binary: a false trail
```
ls -l /opt/snowcrash/level01/gargoyle   # -rwxr-xr-x root root
file / strings / objdump on gargoyle
```
The binary is a telemetry daemon (sensors, XOR crypto, uplink).
`strings`/`objdump` dump hundreds of lines (.rodata sections, crypto,
channels "financial/realtime", "biometric/thermal"...). => DECOY, not the
solution. Running it directly gives "Floating point exception" (no argument).

## 3. The real flaw: the running process
```
ps hax | grep gargoyle
# 735 ? S 0:00 /opt/snowcrash/level01/gargoyle kooda7puivaav1idi4f57q8iq0
```
The daemon runs AS flag01 (process 735), launched with a command-line
argument. In main(): setenv("TOKEN", argv[1]) + crypto_init(argv[1]).

VULNERABILITY: a secret passed as a command-line argument is readable by
EVERY user via `ps` or /proc/<pid>/cmdline.

## 4. Clean extraction (for the defensive write-up)
```
ps -ww -C gargoyle -o args=            # full, untruncated line
# or:
cat /proc/735/cmdline | tr '\0' '\n'
```
Token / flag: kooda7puivaav1idi4f57q8iq0

## 5. Confirm
```
ssh level02@<ip> -p 4242               # password = the token, OK
```

## Flag
```
kooda7puivaav1idi4f57q8iq0
```

## Vulnerability & fix
A secret (key/token) passed as a command-line argument of a privileged
process is visible to everyone via `ps` / `/proc/<pid>/cmdline`. The elaborate
binary is just a lure meant to divert you into disassembly.

Fix: never pass a secret as an argument; read it from a restricted-permission
file, a protected environment variable, stdin, or a secret manager. Lesson:
inspect the SYSTEM around the binary (processes, /proc, services) before diving
into disassembly.
