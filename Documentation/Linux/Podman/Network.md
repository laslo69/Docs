# Podman - Gestion Network

Lors de la création d'un conteneur, Podman lui attribue un mode réseau par défaut

Celui-ci dépend notamment du contexte d'exécution (rootless ou rootful) et de la configuration de Podman

## Creation reseau

### Reseau basique

Lors de la création d'un réseau avec la commande `podman network create test`, un réseau est crée en utilisant les paramètres de configuration par défaut, visible dans `/usr/share/containers/containers.conf`

```bash
# The default subnet for the default network given in default_network.
# If a network with that name does not exist, a new network using that name and
# this subnet will be created.
# Must be a valid IPv4 CIDR prefix.
#
#default_subnet = "10.88.0.0/16"

# DefaultSubnetPools is a list of subnets and size which are used to
# allocate subnets automatically for podman network create.
# It will iterate through the list and will pick the first free subnet
# with the given size. This is only used for ipv4 subnets, ipv6 subnets
# are always assigned randomly.
#
#default_subnet_pools = [
#  {"base" = "10.89.0.0/16", "size" = 24},
#  {"base" = "10.90.0.0/15", "size" = 24},
#  {"base" = "10.92.0.0/14", "size" = 24},
#  {"base" = "10.96.0.0/11", "size" = 24},
#  {"base" = "10.128.0.0/9", "size" = 24},
#]
```

Avec la commande `podman network inspect test`, il est possible de confirmer l'information

```bash
podman network inspect test 
[
     {
          "name": "test",
          "id": "b6d28d6b6bc8e9c0179d8cb53b80f9cd68fc14318ec2cec2ee5dd543c289f9f6",
          "driver": "bridge",
          "network_interface": "podman2",
          "created": "2026-12-16T23:05:48.373034652+01:00",
          "subnets": [
               {
                    "subnet": "10.89.0.0/24",
                    "gateway": "10.89.0.1"
               }
          ],
          "ipv6_enabled": false,
          "internal": false,
          "dns_enabled": true,
          "ipam_options": {
               "driver": "host-local"
          },
          "containers": {}
     }
]
```

### Reseau custom

Il peut être intéressant, de pouvoir organiser ses réseaux podman en définissant manuellement les informations d'adressage IP

Dans un réseau, les containers communiquent par le biais de leurs IP, mais aussi via une résolution DNS fournis nativement par `aardvark-dns` uniquement dans un réseau avec un driver `bridge`

```bash
podman network create --subnet 192.168.100.0/24 --gateway 192.168.100.1 --ip-range 192.168.100.20-192.168.100.30 --driver bridge net-test
```

- --subnet=subnet/cidr : Plage réseau écrit en CIDR (IPv4/6 )
- --gateway=ip : Adresse IP de la gateway ( IPv4/6 )
- --ip-range=start_ip-end_ip : Début et fin plage d'adresse utilisables attribuable ( optionnel )
- --disable-dns : Désactive la résolution DNS ( optionnel )
- --dns=ip : Fournis un serveur DNS ( optionnel )
- --driver [ bridge | macvlan | ipvlan ] : bridge par défaut
- --internal : Isolation total du réseau ( optionnel )
- --ipv6 : Définis l'utilisation d'ipv6 sur le réseau


|Caractéristique|Bridge (Défaut)|Macvlan|Ipvlan|
|:-:|:-:|:-:|:-:|
|Adresse IP|Privée (sous-réseau virtuel interne)|Publique/LAN (même plage que l'hôte)|Publique/LAN (même plage que l'hôte)|
|Adresse MAC|Virtuelle (interne à l'hôte)|Unique par conteneur|Partagée avec l'interface de l'hôte|
|NAT / Port Mapping|Nécessaire (-p 8080:80)|Aucun (accès direct par IP)|Aucun (accès direct par IP)|
|Mode Promiscuous|Non requis|Souvent requis sur le switch/VM|Non requis|
|Communication Hôte ↔ Conteneur	Native (via l'interface bridge)|Bloquée par défaut (sécurité noyau)|Bloquée par défaut|(sauf mode L3 spécifique)|
Support Rootless|Oui (via slirp4netns ou pasta)|Non (nécessite les droits root)|Non (nécessite les droits root)|

- Bridge : Podman crée une interface virtuelle et gère notamment le NAT et la publication de ports.
- Macvlan : chaque interface de conteneur dispose de sa propre adresse MAC. Cela permet de présenter les conteneurs comme des équipements distincts sur le réseau physique.
- Ipvlan : les interfaces des conteneurs partagent généralement l'adresse MAC de l'interface parent, tout en pouvant disposer d'adresses IP distinctes

## Suppression reseau

Pour supprimer un réseau, il faut en premier que plus aucun container ne soit connecté à ce réseau, dans le cas contraire un message d'erreur apparait

Possible de forcer avec le paramètre `-f`, ne supprime pas les containers

La commande `podman network rm <network-name>` permet de supprimer le reseau

## Connecter un container

La commande `podman network connect` permet d'ajouter un réseau à un conteneur déjà existant à condition que son mode réseau soit compatible

si la commande `podman container inspect <container-name> --format '{{.HostConfig.NetworkMode}}'` retourne : `pasta`, le container ne peut pas être ajouté à un réseau, il s'agit d'une incompatibilité entre le mode réseau initial et l'opération network connect

Pour connecter un container à un réseau

```bash
podman network connect <network-name> <container-name>
```

Il est possible de fixer une IP au container que l'on joint au réseau avec les paramètres `--ip=<ipv4-address>` et `--ip6=<ipv6-address>`

La connection d'un container à un second réseau peut-être intéressant dans le cas d'un reverse-proxy par exemple, qui sera le seul container exposé et permettre de rediriger les requêtes sur un autre réseau

## Deconnecter un container

La commande `podman network disconnect` permet de retirer un réseau de la configuration réseau d'un conteneur, sans supprimer le conteneur

```bash
podman network disconnect net-backend nginx
```

## Inspection network

Il est possible, pour obtenir des informations sur un réseau, de pouvoir inspecter sa configuration, avec la commande `podman network inspect <network-name>`

```bash
[
     {
          "name": "net-test",
          "id": "85d429e308a512efea4f6bfd9b8a639e68e435ffcf4d6756d097c544b4ce8013",
          "driver": "bridge",
          "network_interface": "podman1",
          "created": "2026-12-16T23:20:19.724106772+01:00",
          "subnets": [
               {
                    "subnet": "192.168.100.0/24",
                    "gateway": "192.168.100.1",
                    "lease_range": {
                         "start_ip": "192.168.100.20",
                         "end_ip": "192.168.100.30"
                    }
               }
          ],
          "ipv6_enabled": false,
          "internal": false,
          "dns_enabled": true,
          "ipam_options": {
               "driver": "host-local"
          },
          "containers": {}
     }
]
```
