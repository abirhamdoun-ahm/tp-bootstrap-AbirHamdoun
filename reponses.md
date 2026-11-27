# Réponses – TP Bootstrap « Fiche patient »

**Nom, prénom : HAMDOUN ABIR**

## Étape 1

1. Pourquoi faut-il copier le code d'intégration depuis la documentation officielle plutôt que depuis un forum ou un ancien TP ?

   _Votre réponse :_ Il faut copier le code d'intégration depuis la documentation officielle pour garantir l'utilisation de la bonne version de Bootstrap et éviter les erreurs de compatibilité ou de syntaxe.

2. À quoi sert l'attribut `integrity=` ? Et `crossorigin="anonymous"` ?

   _Votre réponse :_ L'attribut integrity permet de vérifier que le fichier téléchargé n'a pas été modifié. L'attribut crossorigin="anonymous" permet de charger le fichier depuis un autre domaine sans envoyer d'informations d'identification de l'utilisateur.

## Étape 3

3. Que se passe-t-il quand la fenêtre devient plus étroite que 768 px ? Quelle classe provoque ce comportement ?

   _Votre réponse :_ Lorsque la fenêtre devient inférieure à 768 px, les éléments s'affichent les uns sous les autres au lieu d'être côte à côte. Ce comportement est provoqué par la classe responsive col-md-*, qui adapte la disposition selon la taille de l'écran.

## Étape 4

4. À quoi sert la classe `table-responsive` ? Comment le vérifiez-vous dans le navigateur ?

   _Votre réponse :_ La classe table-responsive permet de rendre un tableau défilable horizontalement lorsque l'écran est trop étroit pour l'afficher entièrement. On le vérifie en réduisant la largeur de la fenêtre du navigateur : une barre de défilement horizontale apparaît si le tableau dépasse la largeur disponible.

## Étape 5

5. Pourquoi chaque `<label>` possède-t-il un attribut `for` qui correspond à l'`id` d'un champ ?

   _Votre réponse :_ L'attribut for permet de relier le label au champ correspondant grâce à son id. De telle façon que lorsqu'on clique sur le label, le curseur se place automatiquement dans le champ, ce qui améliore l'accessibilité et facilite l'utilisation du formulaire.

## Bilan

6. Citez deux avantages et une limite de Bootstrap par rapport à du CSS écrit à la main.

   _Votre réponse :_ Bootstrap permet de gagner du temps grâce à ses classes et composants prédéfinis. De plus,il facilite la création de pages responsive, adaptées aux différentes tailles d'écran.
   En contre-partie, il offre moins de liberté dans la personnalisation du design et peut donner un aspect similaire à plusieurs sites web.
