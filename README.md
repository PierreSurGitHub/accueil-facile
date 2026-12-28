# Accueil facile

Écran d'accueil simplifié pour tablette Samsung : à chaque déverrouillage, deux grandes
applications au choix, les journaux, le groupe « Placide Apps » et le retour au menu principal.

## Changer les applications à distance

1. Ouvrir [`reglages.txt`](reglages.txt) sur GitHub et toucher le crayon.
2. Coller le lien Play Store de l'application après `application1 =` ou `application2 =`,
   et si on veut un nom de bouton après `nom1 =` ou `nom2 =` :

       application1 = https://play.google.com/store/apps/details?id=org.videolan.vlc
       nom1 = Mes vidéos

3. Enregistrer avec **Commit changes**.

La tablette lit le fichier quand on la déverrouille, si elle a du Wi-Fi. GitHub peut mettre
environ cinq minutes à diffuser un changement.

- Si l'application n'est pas installée sur la tablette, le bouton ouvre sa page Play Store.
- Un choix fait directement sur la tablette reste valable jusqu'à la prochaine modification
  de ce fichier.

## Changer « Placide Apps » à distance

Dans le même fichier, `placide1` à `placide8` contiennent les liens Play Store des applications
et `nomplacide1` à `nomplacide8` les noms affichés. Pour en ajouter une :

    placide3 = https://play.google.com/store/apps/details?id=com.whatsapp
    nomplacide3 = WhatsApp

Pour en retirer une, vider sa ligne `placide`. Si une application n'est pas installée, son bouton
ouvre sa page dans le Play Store.

## Changer les journaux à distance

Dans le même fichier, `journal1` à `journal6` contiennent l'adresse des sites et `titre1` à
`titre6` les noms affichés. Pour ajouter un journal, ajouter deux lignes :

    journal4 = https://www.letemps.ch/
    titre4 = Le Temps

Pour en retirer un, vider sa ligne `journal`. Sans aucun journal, la tablette affiche les trois
d'origine : Blick, Le Matin et 20 minutes.

## Mises à jour

La tablette compare sa version à [`version.txt`](version.txt) quand son écran s'éteint, au plus
une fois par heure, et installe la nouvelle version si elle est autorisée à le faire. Si Android
demande une confirmation, un bouton « Installer la mise à jour » apparaît sur l'écran de choix.
