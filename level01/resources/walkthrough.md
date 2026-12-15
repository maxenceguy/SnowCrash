# Level01 → Level02

## Objectif
Lire le flag de `flag01`, qui devient le mot de passe de `level02`.

## 1. Reconnaissance
```
whoami            # level01
cat README        # "Gargoyles never stop collecting."  (thème : surveillance)
find / -user flag01 2>/dev/null
# /proc/735...                         <-- un PROCESSUS appartient à flag01
# /home/flag01                         <-- pas d'accès
# /sys/fs/cgroup/.../gargoyle.service  <-- un service "gargoyle"
```
Indice clé : flag01 possède un **processus en cours d'exécution** (/proc/735),
pas seulement des fichiers.

## 2. Le binaire : une fausse piste
```
ls -l /opt/snowcrash/level01/gargoyle   # -rwxr-xr-x root root
file / strings / objdump sur gargoyle
```
Le binaire est un démon de télémétrie (capteurs, chiffrement XOR, uplink).
`strings`/`objdump` sortent des centaines de lignes (sections .rodata, crypto,
canaux "financial/realtime", "biometric/thermal"...). => DÉCOR, pas la solution.
Le lancer directement donne "Floating point exception" (aucun argument).

## 3. La vraie faille : le processus en cours
```
ps hax | grep gargoyle
# 735 ? S 0:00 /opt/snowcrash/level01/gargoyle kooda7puivaav1idi4f57q8iq0
```
Le démon tourne EN TANT QUE flag01 (process 735), lancé avec un argument en
ligne de commande. Dans main(): setenv("TOKEN", argv[1]) + crypto_init(argv[1]).

VULNÉRABILITÉ : un secret passé en argument de ligne de commande est lisible
par TOUS les utilisateurs via `ps` ou /proc/<pid>/cmdline.

## 4. Extraction propre (pour la défense)
```
ps -ww -C gargoyle -o args=            # ligne complète, non tronquée
# ou :
cat /proc/735/cmdline | tr '\0' '\n'
```
Token / flag : kooda7puivaav1idi4f57q8iq0

## 5. Confirmation
```
ssh level02@<ip> -p 4242               # mot de passe = le token, OK
```

## Flag
```
kooda7puivaav1idi4f57q8iq0
```

## Vulnérabilité & correctif
Secret (clé/token) passé en argument de ligne de commande d'un processus
privilégié : visible de tous via `ps` / `/proc/<pid>/cmdline`. Le binaire
élaboré n'est qu'un leurre pour détourner vers le désassemblage.

Correctif : ne jamais passer un secret en argument ; le lire depuis un fichier
à permissions restreintes, une variable d'environnement protégée, stdin, ou un
secret manager. Leçon : inspecter le SYSTÈME autour du binaire (processus,
/proc, services) avant de plonger dans le désassemblage.
