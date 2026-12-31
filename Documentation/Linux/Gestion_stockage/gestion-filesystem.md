# Linux - Montage Filesystem

Quand une partition et un filesystem sont crée, il devient nécessaire de monter la partition pour la rendre accessible à l'utilisation

Pour accéder aux fichiers d'un système de fichiers, celui-ci doit être monté dans l'arborescence Linux. Le montage peut être effectué manuellement ou automatiquement, notamment au démarrage du système

***

## Montage manuel

### Montage filesystem

Pour monter une partition manuellement, il faut dans un premier temps créer un répertoire qui va accueillir le système de fichier, habituellement sous le répertoire `/mnt`

Selon qui doit avoir accès, il peut être nécessaire d'adapter les permissions sur le dossier de montage

```bash
mkdir /mnt/HDD1
```

Ensuite il faut repérer le stockage à monter avec la commande `lsblk`

```bash
root@debian:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sr0     11:0    1 1024M  1 rom  
sda    254:0    0   20G  0 disk 
├─sda1 254:1    0 18,9G  0 part /
├─sda2 254:2    0    1K  0 part 
└─sda5 254:5    0  1,1G  0 part [SWAP]
sdb    254:16   0   20G  0 disk 
└─sdb1 254:17   0   20G  0 part 
```

Dans le cas ou, c'est un disque dur ou SSD, `sda` est le disque principal et `sda1` est la partition de boot

`sdb1` est donc la première partition de mon deuxième disque, celui que je veut monter, pour ce faire il faut utiliser la commande `mount /dev/<fs-id> </mnt/<dir>`

Il faut spécifier la partition cible et non le disque  dur complet

```bash
mount /dev/sdb1 /mnt/HDD1
```

il est possible de définir le type de filesystem

```bash
mount -t ext4 /dev/sdb1 /mnt/HDD1
```

La commande `mount` peut être utilisée avec un certain nombre de paramètres

- `-a` : Monter tous les systèmes de fichiers répertoriés dans le fichier `/etc/fstab`
- `-o` ou `--options` : Passer une liste d’options de montage ( voir option de `fstab` ) séparées par des virgules à la commande `mount`, modifie la façon dont le système de fichiers sera monté
- `-r` ou `-ro` : Monter le système de fichiers en lecture seule.
- `-w` ou `-rw` : Monter le système de fichiers en lecture/écriture

***

### Demonter filesystem

Pour démonter un système de fichiers, utilisez la commande `umount` suivie du nom du périphérique ou du point de montage. Si l’on considère l’exemple précédent, les deux commandes ci-dessous sont interchangeables

Il faut bien vérifier que, tous les fichiers du filesystem à démonter ne sont plus ouvert ou un processus ne travail pas sur le filesystem en question, dans le cas contraire un message d'erreur survient et le démontage ne se fait pas

```bash
umount /dev/sdb1
umount /mnt/HDD1
```

Lors du démontage d’un système de fichiers, vous pouvez rencontrer un message d’erreur indiquant que la "cible est occupée" (`target is busy`)

Cette erreur se produit lorsque des fichiers sont encore ouverts sur le système de fichiers. Cependant, il n’est pas toujours évident de savoir où se trouvent ces fichiers ouverts, ni ce qui est en train d’accéder au système de fichiers

Dans ce cas, vous pouvez utiliser la commande `lsof` suivie du nom du périphérique contenant le système de fichiers pour obtenir une liste des processus qui y accèdent ainsi que des fichiers ouverts

```bash
umount /dev/sdb1
umount: /media/carol/External_Drive: target is busy.

lsof /dev/sdb1
COMMAND  PID   USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
evince  3135 carol   16r   REG   8,17 21881768 5195 /media/carol/External_Drive/Documents/E-Books/MagPi40.pdf
```

- `COMMAND` est le nom de l’exécutable qui a ouvert le fichier
- `PID` le numéro du processus
- `NAME` est le nom du fichier ouvert

Dans l’exemple ci-dessus, le fichier `MagPi40.pdf` est ouvert par le programme `evince` (un visualiseur PDF). Si nous fermons le programme, nous pourrons alors démonter le système de fichiers

***

## Montage automatique

Le montage automatique d'un filesystem peut être utile dans le cas ou, le filesystem est un espace de stockage qui doit être automatiquement au démarrage du système ( par exemple, un serveur contenant les logs, ou un espace de stockage pour un serveur de fichier )

Le montage automatique, comme son nom l'indique, se fait automatiquement au boot et permet d'automatiser la tâche, il faut modifier le fichier `/etc/fstab`

***

### Modification fstab

Le fichier `/etc/fstab` contient les spécifications des systèmes de fichiers qui peuvent être montés. Il s’agit là d’un fichier texte dans lequel chaque ligne décrit un système de fichiers destiné à être monté, avec six champs par ligne dans l’ordre suivant

```bash
FILESYSTEM MOUNTPOINT TYPE OPTIONS DUMP PASS
```

- `FILESYSTEM` : Le périphérique qui contient le système de fichiers à monter. Au lieu du périphérique, vous pouvez spécifier l’UUID ou le label de la partition
- `MOUNTPOINT` : L’endroit où le système de fichiers sera monté
- `TYPE` : Le type de système de fichiers ( ext4, xfs, ... )
- `OPTIONS` : Les options de montage qui seront passées à la commande `mount`
- `DUMP` : Indique si les systèmes de fichiers ext2, ext3 ou ext4 doivent être pris en compte pour la sauvegarde par la commande `dump`. En règle générale, ce paramètre est égale à zéro
- `PASS` : Lorsqu’il a une valeur non nulle, il définit l’ordre dans lequel les systèmes de fichiers seront vérifiés au démarrage. En général égale à zéro

Pour connaitre l'UUID de la partition que l'ont veut monter automatiquement via `fstab`, la commande `lsblk`  avec le paramètre `-f` et la partition associé, permet de fournir cette information. La commande `blkid` permet aussi de fournir l'UUID

La sortie standard de `lsblk` contient cependant des informations intéressantes

- `NAME` : Nom du périphérique qui contient le système de fichiers.
- `FSTYPE` : Type du système de fichiers.
- `LABEL` : Étiquette du système de fichiers.
- `UUID` : Identifiant universel unique (UUID) attribué au système de fichiers.
- `FSAVAIL` : L’espace disponible dans le système de fichiers.
- `FSUSE%` : Pourcentage d’utilisation du système de fichiers.
- `MOUNTPOINT` : L’endroit où le système de fichiers est monté

L'avantage d'utiliser l'UUID est que, cet identifiant reste unique et fixe lors de la création du filesystem, même si le port USB qui sert à connecté le périphérique, n'est pas le même, ce qui évite de modifier sans cesse `fstab` pour adapter

Utiliser le label est valide aussi, en alternative au UUID

Par exemple

```bash
/dev/Sdb1  /mnt/HDD1  ext4  defaults 0 0
ou
UUID=dcefdf6a-2f65-4475-a299-4aa7a6b43ed4	/mnt/HDD1	ext4	defaults 0	0
ou
LABEL=Test /mnt/HDD1 ext4 defaults 0 0
```

Après modification du fichier /etc/fstab, il est possible de vérifier que les entrées sont valides et de demander au système de monter les systèmes de fichiers concernés

```bash
mount -a
```

***

### Options fstab

Les options de montage spécifiées dans `OPTIONS` sont une liste de paramètres séparés par des virgules, qui peuvent être génériques ou spécifiques à un système de fichiers

- `atime` et `noatime` : Par défaut, à chaque fois qu’un fichier est lu, les informations de temps d’accès sont mises à jour. Désactiver ceci (avec `noatime`) peut accélérer les entrées-sorties sur le disque
- `auto` et `noauto` : Indique si le système de fichiers peut (ou non) être monté automatiquement avec `mount -a`
- `defaults` : Cette option va passer les options `rw`, `suid`, `dev`, `exec`, `auto`, `nouser` et `async` à `mount`
- `dev` et `nodev` : Indique si les périphériques de type caractère ou de type bloc seront interprétés dans le système de fichiers monté
- `exec` et `noexec` : Permet ou empêche l’exécution de binaires sur le système de fichiers
- `user` et `nouser` : Permet (ou non) à un utilisateur normal de monter le système de fichiers
- `group` : Permet à un utilisateur de monter le système de fichiers s’il appartient au même groupe que celui qui est propriétaire du périphérique correspondant
- `owner` : Permet à un utilisateur de monter le système de fichiers s’il est propriétaire du périphérique concerné
- `suid` et `nosuid` : Autorise ou non les bits SETUID et SETGID à prendre effet
- `ro` et `rw` : Monte un système de fichiers en lecture seule ou en écriture
- `sync` et `async` : Indique si toutes les opérations d’entrées-sorties vers le système de fichiers doivent être effectuées de manière synchrone ou asynchrone. `async` est habituellement la valeur par défaut. La page de manuel de `mount` prévient que l’utilisation de `sync` sur un média avec un nombre limité de cycles d’écriture peut raccourcir la durée de vie du périphérique

***

## Lister montage filesystem

En tapant simplement `mount`, vous obtenez une liste de tous les systèmes de fichiers en cours de montage sur votre système. Cette liste peut être assez conséquente, étant donné qu’en plus des disques attachés à votre système, ce dernier contient également un certain nombre de systèmes de fichiers exécutés en mémoire et destinés à des usages divers

```bash
mount
sysfs on /sys type sysfs (rw,nosuid,nodev,noexec,relatime)
proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
udev on /dev type devtmpfs (rw,nosuid,relatime,size=15971160k,nr_inodes=3992790,mode=755,inode64)
devpts on /dev/pts type devpts (rw,nosuid,noexec,relatime,gid=5,mode=600,ptmxmode=000)
tmpfs on /run type tmpfs (rw,nosuid,nodev,noexec,relatime,size=3224392k,mode=755,inode64)
/dev/nvme0n1p2 on / type ext4 (rw,relatime,errors=remount-ro)
securityfs on /sys/kernel/security type securityfs (rw,nosuid,nodev,noexec,relatime)
tmpfs on /dev/shm type tmpfs (rw,nosuid,nodev,inode64)
cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot,memory_hugetlb_accounting)
none on /sys/fs/pstore type pstore (rw,nosuid,nodev,noexec,relatime)
efivarfs on /sys/firmware/efi/efivars type efivarfs (rw,nosuid,nodev,noexec,relatime)
bpf on /sys/fs/bpf type bpf (rw,nosuid,nodev,noexec,relatime,mode=700)
systemd-1 on /proc/sys/fs/binfmt_misc type autofs (rw,relatime,fd=43,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=13543)
mqueue on /dev/mqueue type mqueue (rw,nosuid,nodev,noexec,relatime)
tracefs on /sys/kernel/tracing type tracefs (rw,nosuid,nodev,noexec,relatime)
debugfs on /sys/kernel/debug type debugfs (rw,nosuid,nodev,noexec,relatime)
hugetlbfs on /dev/hugepages type hugetlbfs (rw,nosuid,nodev,relatime,pagesize=2M)
fusectl on /sys/fs/fuse/connections type fusectl (rw,nosuid,nodev,noexec,relatime)
none on /run/credentials/systemd-journald.service type tmpfs (ro,nosuid,nodev,noexec,relatime,nosymfollow,size=1024k,nr_inodes=1024,mode=700,inode64,noswap)
configfs on /sys/kernel/config type configfs (rw,nosuid,nodev,noexec,relatime)
tmpfs on /tmp type tmpfs (rw,nosuid,nodev,size=16121956k,nr_inodes=1048576,inode64)
/dev/nvme0n1p1 on /boot/efi type vfat (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro)
binfmt_misc on /proc/sys/fs/binfmt_misc type binfmt_misc (rw,nosuid,nodev,noexec,relatime)
sunrpc on /run/rpc_pipefs type rpc_pipefs (rw,relatime)
none on /run/credentials/getty@tty1.service type tmpfs (ro,nosuid,nodev,noexec,relatime,nosymfollow,size=1024k,nr_inodes=1024,mode=700,inode64,noswap)
tmpfs on /run/user/1000 type tmpfs (rw,nosuid,nodev,relatime,size=3224388k,nr_inodes=806097,mode=700,uid=1000,gid=1000,inode64)
gvfsd-fuse on /run/user/1000/gvfs type fuse.gvfsd-fuse (rw,nosuid,nodev,relatime,user_id=1000,group_id=1000)
portal on /run/user/1000/doc type fuse.portal (rw,nosuid,nodev,relatime,user_id=1000,group_id=1000)
```

Pour filtrer la sortie, vous pouvez utiliser le paramètre `-t` pour afficher uniquement les systèmes de fichiers du type correspondant,

Vous pouvez spécifier plusieurs systèmes de fichiers à la fois en les séparant par une virgule : `mount -t ext4,fuseblk`

```bash
mount -t ext4
/dev/nvme0n1p2 on / type ext4 (rw,relatime,errors=remount-ro)
```
