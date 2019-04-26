>Avant l'installation désactiver selinux et iptables ou firewalld, nous les réactiverons ensuite

```console
systemctl disable iptables
systemctl stop iptables
systemctl stop firewalld
systemctl disable firewalld
setenforce 0
```


# Préparation de l'environnament


```console
#useradd geonuser
#yum install httpd -y
#usermod -g apache geonuser
#usermod -a -G root geonuser
#su - geonuser
```

## Sudoers

```console
#visudo
User_Alias ADMINS = geonuser
ADMINS ALL=(ALL) NOPASSWD: ALL
#ADMINS ALL=(ALL) ALL

> IMPORTANT il faut donner les droits de "traverser" à Apache et psql


```console
$sudo chmod go+rx /home/geonuser
```

