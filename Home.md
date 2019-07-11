# MinecraftLauncher-JSON, qu'est-ce que c'est ?
MinecraftLauncher-JSON est un créateur de launcher via un simple fichier de configuration JSON hébergé sur un serveur web.
Vous avez simplement à télécharger le jar du bootstrap (c'est le même pour tout le monde, sachant qu'il y a un système d'auto update 😄 ), à l'ouvrir, et à modifier le fichier `update-url` contenu dans le package `fr/nathanael2611/minecraftlauncherjson/bootstrap/` en y renseignant le lien de votre fichier JSON.

# Comment configurer ce fichier JSON afin de créer mon launcher ?
C'est tout simple, comme dit, cela fonctionne avec un fichier de configuration, où vous renseignerez les différents éléments de votre launcher.
Si vous ne savez pas utiliser JSON, vous pouvez apprendre ici: https://la-cascade.io/json-pour-les-debutants/

## Les différentes étapes de la création de votre launcher
* La configuration du JSON
* La mise en place du serveur S-Update

## La configuration de votre fichier JSON
Les premiers éléments de votre fichier vont être la configuration de la fenêtre, et de son apparence.
1. On vous demande en premier lieu une valeur `launcher-name` qui devra contenir le nom de votre launcher (nom de la fenêtre & du dossier contenant les fichiers du jeu. Ex: %appdata%/.MonSuperLauncher)
2. On vous demandera ensuite de renseigner le champ `has-window-mover` par un boolean (true ou false) pour définir si votre fenêtre pourra être déplacée par un simple drag sur celle-ci.
3. Ensuite, vient le champ `undecorated`. Si cette valeur est sur true, la fenêtre ne sera pas décorée. (pas de bordures par défaut de votre OS, ou encore de bouton fermer/réduire. Utile si vous voulez ajouter les votre)
4. Puis, vous devrez définir une icone à votre launcher. Veuillez simplement mettre un lien vers l'image de votre choix. 
5. Vient ensuite la configuration des paramètres de taille de votre fenêtre. C'est donc un sous objet de type `base-size` contenant les valeurs suivantes qu'il faudra remplir: `width` comme son nom l'indique, c'est la largeur par défaut de votre fenêtre (en pixels), `height` comme son nom l'indique, c'est la hauteur par défaut de votre fenêtre (en pixels), puis ensuite vient la valeur de type boolean (true ou false) `resizable` qui, quand il est sur false, fait en sorte que la fenêtre ne puisse pas être redimensionnée.
6. Ensuite, vous serez encore une fois confronté à un sous objet nommé `background`, qui comme son nom l'indique, définira le type de fond de votre fenêtre. Premièrement, la valeur `type`, qui peut être remplie par "color" ou "image". Vous pouvez donc choisir entre mettre une couleur ou une image en fond. Ensuite, la valeur `value` devra être remplie selon si vous avez choisit une image ou une couleur. Pour ce qui est des couleurs, vous devez mettre une couleur hexadécimale ou écrivez juste "transparent" si vous souhaitez un fond transparent (ce qui avouons le, est inutile ^^). Pour ce qui est des images, comme pour l'icone, mettez simplement le lien vers l'image de votre choix.
7. Passons à la configuration du serveur d'update de votre launcher. Vous allez donc devoir créer un objet nommé "launch" qui va contenir plusieurs paramètres: premièrement `use-custom-jre` qui est un boolean qui définira si oui ou non, un JRE est fourni avec votre launcher. Si vous mettez true, le JRE devra se trouver dans le dossier `/files/JRE/` de votre serveur S-Update. Ensuite, vous aurez `s-update-server` qui contient simplement le lien de votre serveur S-Update. Pour finir vous avez le boolean `url-rewrite` qu'il faut activer si vous devez écrire le index.php pour accéder à votre serveur S-Update depuis votre navigateur. (PS: de base, mettez le en false)
8. Ensuite, viennent les options de confidentialité. (Donc les champs de mot de passe et d'email) pour cela, créez deux objets nommés `username-field` et `password-field`. Ces deux objets se configurent de la MÊME façon. Rien ne change, ce sont les mêmes options à écrire ! Il vous faudra premièrement les valeurs `text-color` qui contiendra la couleur hexadécimale du texte de votre field, `caret-color` qui contiendra la couleur en hexadécimale de la barre clignotante de votre champ, `x` qui contiendra la position X de votre champ sur la fenêtre, `y` qui contiendra la position Y de votre champ sur la fenêtre, `width` et `height` qui contiennent respectivement la largeur et la hauteur de votre champ sur la fenêtre, `save-by-default` qui est un boolean définissant si le champ (mdp ou email) est sauvegardé quand on relance le launcher, `transparent` qui est un boolean définissant si le champ de texte est transparent, puis un objet `font` qui contient les valeurs suivantes: `name` qui est un champ de texte définissant la police d'écriture de votre champ de texte (pour le moment, seules les polices systèmes sont supportées, il n'y a pas possibilité de mettre des fonts custom), `type` qui est un champ de texte contenant "plain", "bold", ou "italic" pour définir le type du texte de votre champ, et enfin "size" qui est un entier contenant la taille du texte de votre champ.
9. Vous mettrez ensuite un array de nommé `components` qui va contenir tous les component graphique de votre launcher. ^^ (la liste des components est plus bas)

## Liste des components
/* La documentation n'est pas terminée veuillez aller voir le JSON d'exemple pour avoir une idée de quoi faire */

# JSON d'exemple
http://kyrgon.fr/nathanael2611/minecraftlaunchergenerator/test.json