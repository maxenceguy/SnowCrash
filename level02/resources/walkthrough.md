# Level02 → Level03

## Objectif
Lire le flag de `flag02`, qui devient le mot de passe de `level03`.

## 1. Reconnaissance
```
whoami            # level02
cat README        # "A Kourier never loses a package. Even after delivery."
```
Le README donne le thème : **kourier** (coursier) et l’idée qu’un colis
reste quelque part **même après livraison** → chercher une trace / fichier
temporaire laissé derrière, pas seulement le binaire.

Comme aux niveaux précédents, le challenge est sous `/opt/snowcrash/` :

```
ls -la /opt/snowcrash/level02/
# -rwxr-xr-x  1 root root 26696 ... kourier
```

## 2. Inspecter le binaire avec strings
Plutôt que de lancer tout de suite, on extrait les chaînes liées à kourier
(chemins, configs, fichiers temporaires) :

```
strings /opt/snowcrash/level02/kourier | grep kourier
# kourier
# /tmp/kourier_delivery.tmp
# /etc/kourier/routing.conf
# /var/run/kourier_manifest.db
# kourier.c
```
L’indice du README (“even after delivery”) colle avec
**`/tmp/kourier_delivery.tmp`** : un fichier de livraison encore présent.

## 3. Lire le fichier temporaire
```
cat /tmp/kourier_delivery.tmp
# qi0mauch9ahksha8b6dfe3p0kq
```
Le “colis” n’a pas été nettoyé après livraison : le flag est dedans.

## 4. Confirmation
```
ssh level03@<ip> -p 4242               # mot de passe = le contenu du .tmp, OK
```

## Flag
```
qi0mauch9ahksha8b6dfe3p0kq
```

## Vulnérabilité & correctif
Données sensibles (token / flag) écrites dans un fichier temporaire world-readable
sous `/tmp`, et non effacées après usage. N’importe quel utilisateur local peut
les lire.

Correctif : ne pas laisser de secrets dans `/tmp` ; utiliser un fichier à
permissions strictes (0600, propriétaire restreint), l’effacer après usage
(`unlink` immédiat), ou passer par un mécanisme de secrets / mémoire uniquement.
Leçon : le README pointe souvent vers un artefact *laissé derrière* (processus,
fichier tmp, log), pas forcément vers le reverse du binaire.
