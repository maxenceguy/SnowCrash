# Level02 → Level03

## Goal
Read `flag02`'s flag, which becomes the password for `level03`.

## 1. Recon
```
whoami            # level02
cat README        # "A Kourier never loses a package. Even after delivery."
```
The README gives the theme: **kourier** (courier) and the idea that a package
stays somewhere **even after delivery** → look for a leftover trace / temp
file, not just the binary.

As in previous levels, the challenge lives under `/opt/snowcrash/`:

```
ls -la /opt/snowcrash/level02/
# -rwxr-xr-x  1 root root 26696 ... kourier
```

## 2. Inspect the binary with strings
Rather than running it right away, extract the kourier-related strings
(paths, configs, temp files):

```
strings /opt/snowcrash/level02/kourier | grep kourier
# kourier
# /tmp/kourier_delivery.tmp
# /etc/kourier/routing.conf
# /var/run/kourier_manifest.db
# kourier.c
```
The README hint ("even after delivery") matches
**`/tmp/kourier_delivery.tmp`**: a delivery file still present.

## 3. Read the temp file
```
cat /tmp/kourier_delivery.tmp
# qi0mauch9ahksha8b6dfe3p0kq
```
The "package" was not cleaned up after delivery: the flag is inside.

## 4. Confirm
```
ssh level03@<ip> -p 4242               # password = the content of the .tmp, OK
```

## Flag
```
qi0mauch9ahksha8b6dfe3p0kq
```

## Vulnerability & fix
Sensitive data (token / flag) written to a world-readable temporary file under
`/tmp`, and not erased after use. Any local user can read it.

Fix: do not leave secrets in `/tmp`; use a file with strict permissions (0600,
restricted owner), erase it after use (immediate `unlink`), or keep it only in
a secrets mechanism / memory. Lesson: the README often points to an artifact
*left behind* (process, tmp file, log), not necessarily to reversing the
binary.
