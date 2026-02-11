# Processus Squelette de démonstration d'alimentation et de dépilement d'une file d'attente
# ALIMENTATION ET TRAITEMENT D'UNE FILE D'ATTENTE ORCHESTRATOR A PARTIR DE FICHIERS EN ENTREE
***ce fichier utilise la notation markdown, voir par ex:  https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
Il est plus lisible dans git.intra.cnaf ou avec un viewer de markdown (par exemple Visual Studio Code)***

## Important : Si vous utilisez Git téléchargez une copie de ce projet
**(ne le clonez pas, vous n'avez pas de raison de le mettre à jour si vous faites un nouveau projet)
(sauf si vous voulez améliorer ce projet :-))**

**Modifiez ce fichier pour décrire le fonctionnement de votre process et/ou les API implémentées**

# Fonctionnement de ce projet de démonstration
1- L'automate charge les fichiers fournis en entrée (s'ils existent) dans une file d'atente de traitements (chaque ligne du fichier correspond à une donnée à traiter). Dans notre exemple le fichier d'entrée est constitué des colonnes matricule, nom, prénom, code pièce, date.

2- L'automate lance le(s) applicatif(s) nécéssaire(s) au traitement, par exemple Nims.

3- L'automate commence une transaction en dépilant le prochain élément de la file d'attente, et tente de le traiter. Dans le cas de la démo, il écrit seulement une information dans le fichier de log.

4- L'automate termine la transaction, et selon le bilan du traitement (succès, échec etc ..) modifie le statut de l'élement dépilé. En cas de succès, l'élément est dépilé, en cas d'échec technique il est remis en file d'attente en vue d'un traitement ultérieur, en cas d'échec suite au non respect d'une règle métier, il est dépilé.

5- S'il existe d'autres éléments dans la file d'attente, la boucle d'execution reprend au point 3

6- Le processus se termine, et envoie par mail un bilan avec une extraction des logs d'execution.

# Execution de ce projet de démonstration
Assurez vous d'être connecté à l'Orchestrator, et d'avoir effectué la configuration de votre machine de développement (**TODO ajouter lien documentation ICI**)

Si votre automate utilise Nims [vérifiez les prérequis du Studio](#studio-nims-edge)

**A ce stade, vous devez connaitre les valeurs des assets ROBOT_Data, Robot_Results, ROBOT_Private**

Copiez le fichier 'ParamCaf.json' situé dans le dossier de ce projet dans le dossier `ROBOT_Data\Input`
Vous pouvez modifiez le paramètrage, en indiquant par exemple votre adresse mail afin de recevoir le mail de bilan.
En phase de production, vous pourrez modifier ce fichier afin de régler certains paramètres, sans avoir à republier le processus sur l'Orchestrator.

Copiez le fichier de démo 'Tests/demo.csv' dans `ROBOT_Data\Input`. Ce fichier sera utilisé pour alimenter la file d'attente.

Vous pouvez modifier le fichier config/ParamProcess.json afin de spécifier certains paramètres propres au processus, par exemple le nom de l'activité Nims à lancer. En phase de production, toute modification de ce fichier nécessite une nouvelle publication sur l'Orchestrator.

Vous pouvez vérifiez les traces d'execution dans la console du Studio.
Les fichiers suivants sont créés :
- ROBOT_Data/Queue : les éléments de la file d'atente
- ROBOT_Results/logs (et ROBOT_Private/logs) : le fichier de log de l'execution

## Fichiers de paramètages

#### ParamCaf.json
Rappel : ce fichier est situé dans `ROBOT_Data\Input'. Il contient les paramètres de configuration liés à l'utilisateur final, ou au  contexte 'dutilisation etc ...
Les paramètres disponibles dans le projet de démo, sont les suivants, vous pouvez évidemment rajouter tous les paramètres qui dont vous avez besoin :

Nom du paramètre | Description | Exemple | Valeur par défaut
--- | :--------------------- | :----- | :---
`inputDataFiles` | Défini l'emplacement et le nom des fichiers de données d'entrées qui seront chargés dans la fille d'attente pour être traités par l'automate.<br>Si le chemin est relatif, les fichiers seront recherchés dans `ROBOT_Data\Input`. Les fichiers au format CSV et Excel sont pris en charge. | <ul><li>\*.csv</li><li>\*.xls</li><li>\\\\sidrestit.intra.cnaf\\restit\\orga331\\public<br>\\Robots\\corb\*.csv</li></ul> | Vide. L'automate ne charge aucun fichier si la clé est absente ou vide
`inputDataFilesSheet` | Nom de la feuille dans le cas où les fichiers spécifiés par `inputDataFiles` sont de type Excel | "Feuil1" | "Feuil1" 
`varDestinatairesBilan` | Mail du/destinataire destinataire du bilan | prenom.nom@cafxx.caf.fr | Valeur obligatoire
`NbDossiermax` | Nombre maximal de dossiers traités lors d'une execution de l'automate (càd d'élément dépilés de la file d'attente). Permet de limiter la durée d'exécution, afin d'optimiser le temps alloué à chaque processus. | 1000 |50

### ParamProcess.json
Rappel : Ce fichier est situé dans le dossier 'Config' dans le code source de l'automate. Il contient des paramètres définis par le développeur, et qui sont indépendant de l'utilisateur final.

**Nota : il est strictement interdit**  de stocker des mot de passe dans ce fichier. Pour stocker des mot de passe vous **devez** utliser un 'credential' stocké dans l'Orchestrator.

Nom du paramètre | Description | Exemple | Valeur par défaut
--- | :--------------------- | :----- | :---
`varQueueMode` | Définit le type de la file d'attente : [Local,Orchestrator,chainee vide]. Si le type est une chaine vide aucune file d'attnte ne sera créée<br>**Attention** si votre automate doit stocker dans la file d'attente des données personnelles, il est recommandé d'utiliser une file locale, et de ne pas stocker ces données dans le Cloud Orchestrator | Local
`robotType` | Type de robot : [unattended,attended] <br>Il est préférable de spécifier ce paramètre quand le robot fonctionne en mode 'attended' afin d'optimiser son temps de démarrage | unattended
`varLigneCommandeIntweb` | Ligne de commande pour lancer l"intégration Nims (inutile, normalement l'intégration devrait etre lancée automatiquement à l'ouverture de session) | | Vide 
`varActiviteNims`| Nom de l'activité Nims à lancer au démarrage de l'automate. Aucune activité n'est lancée si ce paramètre est vide| Analyser les dossiers | Vide

Les paramètres suivants ne sont pas utilisé par le projet de démo, mais constituent une convention de nommage qu'il est souhaitable de partager : 
Nom du paramètre | Description | Exemple | Valeur par défaut
--- | :--------------------- | :----- | :---
`varCodeService` | Code Service de la corbeille de traitement vidée par l'automate| PF | Vide
`varCodeDistribution` | Code Distribution corbeille de traitement vidée par l'automate| ADRSA |
`ReaffCodeServiceErr` | Code Service corbeille de réaffection en cas d'erreur de traitement | PF | Vide
`ReaffCodeDistributionErr`| Code Service corbeille de réaffection en cas d'erreur de traitement (traitement par un GCA) | GCA01 | Vide

# Modification du code de ce projet

## Fichiers du projet
 Nom | Description |
 --- | ---
 Main.xaml | Workflow de démarrage du proces
 ParamCaf.json | Fichier de configuration à personnaliser et à copier dans 'ROBOT_Data\Input'
 Tests/demo.csv | Fichier de données de démo à copier dans 'ROBOT_Data\Input'
 templates/*.html | Modèles de mails
 MainProcess/*.xaml | Workflow du processus. AJoutez vos workflow dans ce dossie
 Exceptions/*.xaml | Workflows de gestion des exceptions
 config/ParamProcess.json | Fichier de configuration du processus
 cnaf.api.* | Framework Cnaf, ces fichiers **ne doivent pas être modifiés**<br>Vous pouvez supprimer les modules inutilisés par votre processus
 assets/*.json | FIhciers à copier dans 'Robot_Common\assets'



## Arborescence d'appel des workflows :


* Main
* ->Initialisation
* ->BouclePrincipale _(peut appeler GestionException)_
* -->TraitementPrincipal _(peut appeler GestionException)_
* ->Terminaison


## Utilisation

### Workflow Initialisation
Ce workflow effectue les intialisatins nécessaires : chargement des fihciers de configurations, chargement des assets, initialisations des dictionnaires utilisés dans la suite du traitement, création de l'arboresscence des dossiers.



### Workflow BouclePrincipale
Ce workflow implémente une liste 'en dur' de dossiers (qu'il faut donc supprimer). Vous devez adapter la boucle principale qui va itérer sur les différents éléments traités par votre workflow.
Le fonctionnement suppose ici que chaque élément peut etre traité indépendamment, et dans cette optique capture les exceptions qui 
se produisent pendant un traitement et gére passage au traitement de l'élément suivant.

### Workflow TraitementPrincipal
Ce workflow implémente le traitement principal sur l'élement qui lui a été fourni par la boucle principale.
Votre traitement commence réellement ici.


### Workflow Terminaison
Ce workflow est appelé dans tous les cas (même en cas d'exception grace au try/catch situé dans la boucle principale).
Il doit contenir tous les nettoyages ou opérations pour terminer proprement le processus.
Il appelle `cnaf.api.utils.updateExchangeFolders`, qui effectue la copie des fichiers de log et d'output produits par le workflow 
et qui doivent être mis à disposition des Caf (copie depuis le partage 'robots' vers 'data').

### Workflow GestionException
Ce workflow est appelé par `Boucle principale` et `TraitementPrincipal` quand une exception se produit. Vous devez effectuer les opérations nécessaires en cas d'echec du traitement courant 
(par exemple refermer toutes les fenetres ouverts etc ..) pour etre sûr de revenir dans un état stable avant de continuer le processus.

![Fonctionnement Squelette](./squelette.jpg)


## Personnalisation du code
- Dans le workflow Initialisation.xaml, ajoutez si nécessaire les noms des assets, credentials et paramètres dans `loadParameters` (voir cnaf.api.utils.loadParameters)
- Choisir un nom unique de processus, il sera utilisé pour créer des dossiers de travail
- Dans le workflow 'Main.xaml', modifiez le nom de la variable `codeProcess` (qui vaut par défaut 'SQUELLETTE_QUEUE') avec le nom du processus choisi précédemment. (ce nom ne doit contenir aucun des caractères suivants : /\\:?\* )
- Dans le workflow 'Main.xaml', vous pouvez gérer un bilan de traitement complémentaire (à paramètrer dans la séquence 'Transactions à traiter')
- Dans le workflow 'Boucle Principale.xaml' ajouter le lancement de l'application/site web nécessaire au fonctionnement du processus. Par défaut, si le paramètre 'varActiviteNims' du fichier ParamCaf.json est spécifié, le robot lancera l'activité Nims définie.
- Dans le workflow 'Boucle Principale.xaml' définir les règles de gestion en cas d'exception pendant le traitement d'un élément (item) de la file d'attente : soit l'item est retenté dés que possible mais pas plus de 3 fois (passer FAILED dans UpdateTransactionStatus), soit il sera retenté dans une heure sans limite du nombre de tentatives  (passer POSTPONE dans UpdateTransactionStatus)
- Dans le workflow 'TraitementPrincipal.xaml' implémenter le traitement d'un élement de la file d'attente. A l'issu du traitement, vous devez passer l'item dans un état en rapport avec le traitement (SUCCESS, FAILED, BUSINESSERROR, POSTPONE)  
    - SUCCESS : le traitement de l'item a bien été réalisé, il est sorti de la file d'attente
    - POSTPONE : le traitement de l'item n'a pas été réalisé, on veut repousser son traitement ultérieurement (dans une heure)
    - FAILED : le traitement de l'item a échoué pour une raison TECHNIQUE, on veut retenter son traitement dès que possible (et jusqu'à concurrence de nbMaxRetry fois, par défaut 3 fois)
    - BUSINESSERROR:  le traitement de l'item a échoué pour non respect d'une règle métier, son traitement est abandonné, l'item est sorti de la file d'attente
- Dans le workflow 'exportBilanTraitement.xaml', indiquer les noms des colonnes du fichier de log à transmettre à l'utilisateur final, ainsi que les critères de sélection des lignes à transmettre (pour plus de détail voir la documentation sur les API de log dans le dossier cnaf.api.utils)
- Dans le fchier 'templates/Bilan.html' : personnaliser le mail envoyé à l'utilisateur final à la fin de chaque execution du robot.

## <a name="studio-nims-edge">Compatibilité entre le Studio et Nims en version Edge</a>

Notez qu'à partir de juin 2022, Nims fonctionne avec Edge et non Internet Explorer. 
Si vous utilisez une version de **UIPath Studio inférieur ou égale à 2022.4** vous **devez** respecter les éléments suivants :
- ajouter la librairie 'UIPath' en version **exacte** **20.10.8119.20486** (depuis le Studio, voir le menu 'Gérer les dépendances')
- mettre à jour la librairie UiPath.UIAutomation.Activities en version  **20.10.11**
- sur la machine de développement executant le Studio la variable d'environnement suivante doit être positionnée :
 ``UIPATH_ALLOW_IE_MODE_WITHOUT_EDGE_EXTENSION=1``

Si vous ne respectez pas ces prérequis, le pilotage de l'IHM de Nims sous Edge ne fonctionnera pas.




