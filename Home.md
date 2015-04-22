# Welcome to the csudoci wiki!

## Synchroniser sa copie local du dépôt avec cette version sur GitHub

Pour synchroniser sa copie locale avec le dépôt GitHub, par exemple après l'application d'un correctif, il faut exécuter les instructions suivantes dans un terminal :

```bash
# se rendre dans la racine du dépôt `csudoci` avec 
$ cd csudoci
# synchroniser le dépôt avec le dépôt original
$ git pull
# installer le package modifié
$ sudo python3 setup.py install
```
