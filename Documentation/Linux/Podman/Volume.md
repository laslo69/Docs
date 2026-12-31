# Podman - Gestion Volume

Par défaut, les volumes en rootless sont stockés dans :

`~/.local/share/containers/storage/volumes/<volume_name>/_data`

Il est possible de modifier le dossier de stockage par défaut en modifiant le graphroot

Il faut cependant 2-3 éléments

- ID système utilisateur
- Fichier configuration
- Dossier de stockage ( générer automatiquement par podman avec la déclaration graphroot)

Il faut dans un premier temps, copier le fichier de configuration

```bash
cp /usr/share/containers/storage.conf ~/.config/containers/storage.conf
```

une modification du fichier de configuration s'impose pour les lignes `graphroot` et `runroot`

- Graphroot = emplacement du stockage persistant
- runroot = emplacement des données temporaires utilisées pendant l'exécution

Pour avoir l'UID de l'utilisateur

```bash
id
uid=1000(alex) gid=1000(alex) groups=1000(alex),24(cdrom),25(floppy),29(audio),30(dip),44(video),46(plugdev),100(users),101(netdev),102(scanner),106(lpadmin),113(libvirt),989(docker),993(kvm)
```

ensuite modifier les 2 lignes en questions

```bash
[storage]
driver = "overlay"
runroot = "/run/user/1000/containers/storage"
graphroot = "/mnt/HDD/Podman-Storage"
```

Une fois fait, il faut utiliser la commande `podman system reset`

Attention : La commande podman system reset supprime tous vos conteneurs, images et volumes existants dans l'ancien répertoire

## Type volume

Podman à 2 types de volumes principaux

- Volume nommé : volume créé et géré par Podman
- Volume monté : montage d'un fichier ou répertoire existant de la machine hôte dans un conteneur

## Creation volume

La création d'un volume se fait très simplement via la commande `podman volume create <volume_name>`

```bash
podman volume create vol-test
vol-test
```

que l'ont peut retrouver avec la commande `podman volume ls` qui permet de lister les volumes existant

```bash
podman volume ls
DRIVER      VOLUME NAME
local       vol-test
```

il est possible d'ajouter un label, qui ne sert que à donner une information additionnelle sans effet sur le volume, avec le paramètre `--label key=value`

```bash
podman volume create --label foo=bar vol-test
```

Le premier volume n'ayant pas de label, est représenté par `map[]` tandis que le second affiche bien le label

```bash
podman volume ls --format '{{.Labels}}'
map[]
map[foo:bar]
```

Il est possible d'inspecter les informations d'un volume pour obtenir des informations sur celui-ci avec la commande `podman volume inspect <volume_name>`

```bash
podman volume inspect vol-test 
[
     {
          "Name": "vol-test",
          "Driver": "local",
          "Mountpoint": "/mnt/HDD/Podman-Storage/volumes/vol-test/_data",
          "CreatedAt": "2026-12-16T14:58:21.131845261+01:00",
          "Labels": {},
          "Scope": "local",
          "Options": {},
          "MountCount": 0,
          "NeedsCopyUp": true,
          "NeedsChown": true,
          "LockNumber": 0
     }
]
```

## Suppression volume

La suppression d'un volume est simple mais doit respecter un point

un volume ne peut pas être supprimé normalement tant qu'un conteneur le référence, même si ce conteneur est arrêté

Il faut donc supprimer le conteneur concerné avant de supprimer son volume

```bash
podman volume rm <volume_name>
```

## Montage Volume

Le montage de volume via `-v` et `--mount` est inter-changeable selon la préférence

L'option `-v` crée automatiquement le volume si il n'existe pas

### Named volume

Un volume nommé peut être affecté à un container lors de la création du container

le volume doit pointer vers un répertoire à l'intérieur du container, comme par exemple le dossier comprenant le fichier index.html de apache2 ( httpd )

Il est possible de la sorte, en créant un fichier dans le dossier du volume `/mnt/HDD/Podman-Storage/volumes/vol-test/_data`, de pouvoir remplacer le fichier par défaut du container, mais surtout de pouvoir déployer très facilement un site, application, BDD, etc...

```bash
echo "Hello world" > /mnt/HDD/Podman-Storage/volumes/vol-test/_data/index.html
podman run -d -p 8080:80 -v volume-test:/usr/local/apache2/htdocs docker.io/library/httpd
ou
podman run -d -p 8080:80 --mount type=volume,source=volume-name,target=/usr/local/apache2/htdocs docker.io/library/httpd
```

une fois le container en route

```bash
curl 127.0.0.1:8080
hello world
```

### Bind volume

Le montage d'un dossier via l'option `--mount type=bind,src=/path/to/data,target=/path/to/data`

Le bind va permettre de monter un dossier déja existant 

```bash
mkdir web
echo "Hello world" > web/index.html
podman run -d -p 8080:80 --mount type=bind,src=./web,target=/usr/local/apache2/htdocs docker.io/library/httpd
ou
podman run -d -p 8080:80 -v ./web:/usr/local/apache2/htdocs docker.io/library/httpd
```

### Read-only

Le mode lecture seule empêche le conteneur de modifier le contenu du montage

En revanche, les modifications effectuées directement sur les fichiers de l'hôte restent possibles et sont visibles dans le conteneur

```bash
podman exec app rm /app/config/app.conf
# Output: rm: cannot remove '/app/config/app.conf': Read-only file system
```

Pour le monter en lecture seul, il faut ajouter un paramètre `read-only`

```bash
podman run -d -p 8080:80 --mount type=bind,src=./web,target=/usr/local/apache2/htdocs,readonly=true docker.io/library/httpd
ou
podman run -d -p 8080:80 -v ./web:/usr/local/apache2/htdocs:ro docker.io/library/httpd
```
