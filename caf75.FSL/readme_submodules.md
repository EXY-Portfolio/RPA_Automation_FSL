# Mise au propre des Submodules Git dans un Assistant Digital
- Par curriosité on vérifie les submodules correctement installés
    > git submodule

- Créer une branche de travail:
    > git checkout -b mise-en-ordre-des-submodules
## Supression des submodules/dossiers cnaf.api.*

- Supprimer le suivi par Git des dossier `cnaf.api.*`
    > git rm -r --cached cnaf.api.*

- Supprimer les définitions de submodules dans le fichier `.gitmodules`
    ```PowerShell
        [submodule "cnaf.api.utils"]
            path = cnaf.api.utils
            url = git@gitlab.si.cnaf.info:adam/api/cnaf.api.utils.git
            branch = master
    ```

- Supprimer les définitions de submodules dans le fichier `.git/config`

    Normalement il n'y a que celles initialement retournées par `git submodule` fait en début de process. Même format de donnée, généralement avec uniquement la clef `url`

- Commit
    > git add .gitmodules 
    
    > git commit -m "Supression des définitions de submodules et du tracking git des dossiers cnaf.api.*"

- Supprimer les dossier `cnaf.api.*`
    > Remove-Item -Recurse -Force cnaf.api.*

- Supprimer les dossier Git présent dans `.git/modules`
    > Remove-Item -Recurse -Force .git/modules/cnaf.api.*

- A ce niveau du traitement :
    - Votre git status doit être *clean*
    - `git submodule` ne doit plus rien vous retourner


## Recherche des Api Cnaf utilisées dans le projet
L'objectif étant de ne remettre que les Api effectivement utilisées dans votre projet

- Dans tous les fichiers du projet on recherche les lignes où on trouve `cnaf.api.`
    ```PowerShell
        $lignes = Get-ChildItem -Recurse -File | Select-String -Pattern "cnaf.api." | ForEach-Object { $_.Line }
    ```

- Tableau pour stocker les noms des API
    ```PowerShell
        $cnafApiNoms = @()
    ```

- Expression régulière pour extraire les noms des API
    ```PowerShell
        $regex = 'WorkflowFileName="([^/\\\\]+)'
    ```

- On extrait les noms des API trouvées
    ```PowerShell
        $cnafApiNoms = $lignes | ForEach-Object { if ($_ -match $regex) { $matches[1] } } | Select-Object -Unique
    ```

- Les API trouvées sont
    ```PowerShell
        $cnafApiNoms
    ```


## Installation des API en tant que submodule

- Définition des repos des submodules (il en manque sûrement)
    ```PowerShell
        $repos = @{ 
            'cnaf.api.utils' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.utils.git';
            'cnaf.api.queue' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.queue.git';
            'cnaf.api.nims' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.nims.git';
            'cnaf.api.ged' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.ged.git';
            'cnaf.api.template' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.template.git';
            'cnaf.api.html2pdf' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.html2pdf.git';
            'cnaf.api.nims.dicoficheclient' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.nims.dicoficheclient.git';
            'cnaf.api.proxy' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.proxy.git';
            'cnaf.api.isu.agentcaf' = 'git@gitlab.si.cnaf.info:adam/api/cnaf.api.isu.agentcaf.git';
        }
    ```
- Installation des submodules
    ```PowerShell
        $cnafApiNoms | Foreach-Object { if ($repos.ContainsKey($_)) { git submodule add $($repos[$_]) $_ } }
    ```

- Si vous souhaitez installer d'autre submodule
    > git submodule add \<ApiRepoUrl> \<ApiName>

- Mise à jour de vos submodules
    > git submodule update

- Commit
    > git commit -m "Installation des API Cnaf utilisées par le projet"

## Fin de processus
- Vérifier le bon fonctionnement de votre projet
- Push de votre branche `mise-en-ordre-des-submodules` pour la création d'une Merge-Request vers la branche principale du projet