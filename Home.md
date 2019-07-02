# MinecraftLauncher-JSON, qu'est-ce que c'est ?
MinecraftLauncher-JSON est un créateur de launcher via un simple fichier de configuration JSON hébergé sur un serveur web.
Vous avez simplement à télécharger le jar du bootstrap (c'est le même pour tout le monde, sachant qu'il y a un système d'auto update 😄 ), à l'ouvrir, et à modifier le fichier `update-url` contenu dans le package `fr/nathanael2611/minecraftlauncherjson/bootstrap/` en y renseignant le lien de votre fichier JSON.

# Comment configurer ce fichier JSON afin de créer mon launcher ?
C'est tout simple, comme dit, cela fonctionne avec un fichier de configuration, où vous renseignerez les différents éléments de votre launcher.
Si vous ne savez pas utiliser JSON, vous pouvez apprendre ici: https://la-cascade.io/json-pour-les-debutants/

## Les différentes étapes de la création de votre launcher
* La configuration du JSON
* La mise en place du serveur S-Update

### La configuration de votre fichier JSON
Les premiers éléments de votre fichier vont être la configuration de la fenêtre, et de son apparence.
1. On vous demande en premier lieu une valeur `launcher-name` qui devra contenir le nom de votre launcher (nom de la fenêtre & du dossier contenant les fichiers du jeu. Ex: %appdata%/.MonSuperLauncher)
2. On vous demandera ensuite de renseigner le champ `has-window-mover` par un boolean (true ou false) pour définir si votre fenêtre pourra être déplacée par un simple drag sur celle-ci.
3. Ensuite, vient le champ `undecorated`. Si cette valeur est sur true, la fenêtre ne sera pas décorée. (pas de bordures par défaut de votre OS, ou encore de bouton fermer/réduire. Utile si vous voulez ajouter les votre)
4. Pus, vous devrez définir une icone à votre launcher. Veuillez simplement mettre un lien vers l'image de votre choix. 
5. Vient ensuite la configuration des paramètres de taille de votre fenêtre. C'est donc un sous objet de type `base-size` contenant les valeurs suivantes qu'il faudra remplir: `width` comme son nom l'indique, c'est la largeur par défaut de votre fenêtre (en pixels), `height` comme son nom l'indique, c'est la hauteur par défaut de votre fenêtre (en pixels), puis ensuite vient la valeur de type boolean (true ou false) `resizable` qui, quand il est sur false, fait en sorte que la fenêtre ne puisse pas être redimensionnée.
