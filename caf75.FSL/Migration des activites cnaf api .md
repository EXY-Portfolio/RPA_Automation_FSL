# Mode opératoire pour migrer un projet utilisant les submodules cnaf.api.* en activité

L'utilisation des submodules git cnaf.api.* est **dépéciée. Ces modules ne sont plus maintenus
 depuis mars 2025**. Ils sont remplacés par des activités qui sont directement intégrées dans le Studio UIPath. Les activités gérent également de façon plus efficace les dépendances, leur execution est plus rapide car ils sont précompilés.

 ![alt text](cnaf_activities.png)

 La migration depuis les workflows importés par les submodules d'effectue grâce à un script de mise à jour qui remplace l'appel au workflow par l'invocation de l'activité correspondante.

Les différentes phases de migration sont décrites ci-dessous.

## 1- Supprimer les submodules
- Supprimer les références aux repositories des submodules 
    - Supprimer le suivi par Git des dossier `cnaf.api.*` : 
       ``` Powershell
       git rm -r --cached cnaf.api.* 
       ```
     - Supprimer le fichier .gitmodules
     - Supprimer les définitions de submodules dans le fichier `.git/config
     - Supprimer les dossiers cnaf.api.* dans .git/modules
     - Dans le dossier du projet supprimer tous les dossiers cnaf.api.*

## 2- Migrer les appels aux workflow des API, et remplacement par l'activité correspondante

- Récupérer le script dans ce repository : `git@gitlab.si.cnaf.info:adam/powershell/uipath-parser.git`
- Lancer le script de migration de votre projet : ./UIPath-Migrate.ps1 -ProjectPath "chemin du dossier du projet"
```Powershell
./UIPath-Migrate.ps1  -ProjectPath "c:\adam\squelette-file"
``` 
- Vérifier si le script s'excute normalement. Il liste l'ensemble des modifs faites dans les workflow. Tout fichier modifié est sauvegardé horodaté sous l'extension '*.xaml.old'

## 3- Ajout des dépendances dans le projet
- Ouvrir le projet
- Faire clic droit 'Manage packages' ou 'Gérer les packages' et ajouter les dépendances nécessaires : faire une recherche des paquets 'cnaf.api' et ajouter ceux dont vous avez besoin. Ifaut ajouter au minimum 'cnaf.api.utils'. 
![alt text](manage_dependencies.png)
Sélectionner de préférence 'Lower applicable Version' 
![alt text](depencie_version.png)
- Cliquer sur 'Enregistrer' : les paquets sont téléchargés automatiquement depuis Nexus. Vérifiez d'éventuels messages d'erreurs ou de conflit.
- En cas de nécessité les versions de certains paquets puevent être mis à jour : confirmez et accpeter en cliquant sur 'Oui'
![alt text](dependencie_upgrade.png)

## 4- Vérifier la migration
- Faire une première vérification que tout s'est bien passé, en lancant une vérification du projet : meu 'Design/Analyze project'. 
Exemple d'erreur rencontrée :
```
MainProcess/exportBilanTraitement.xaml: Compiler error(s) encountered processing expression "{}{"dateheure-log","idDossier","etatDossier","nomTrt","commentaire","matricule","nom","prenom"}".
Fin d'expression attendue.
```
Ce genre de pb est dû à une expression qui était déjà incorrecte avant la migration (accolades en trop au début de l'expression), solution : corriger l'expression.

il se peut également que vosu ayez oublié d'importer un paquet, dans ce cas une activité ne sera pas reconnu : ajoutez le package.

**Si d'autres problémes de migration sont rencontrés, ou si le worklow ne se charge pas dans l'éditeur, contacter le mainteneur du script de migration** 

- Executer le project et vérifier qu'il n'y ait pas d'erreur d'execution