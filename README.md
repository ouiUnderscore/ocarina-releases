# Ocarina

Application Android pour écouter sa musique depuis un serveur
[Navidrome](https://www.navidrome.org/) (ou tout serveur Subsonic /
OpenSubsonic) : bibliothèque, playlists et favoris, statistiques d'écoute,
Android Auto.

Ce dépôt ne contient que les versions publiées de l'application (fichiers
APK). Le code source est privé.

## Installer

1. Ouvrir la [dernière version](../../releases) depuis le téléphone.
2. Télécharger le fichier qui convient :
   - `ocarina-<version>-arm64-v8a.apk` : la plupart des téléphones ;
   - `ocarina-<version>-armeabi-v7a.apk` : anciens téléphones, si le premier
     ne s'installe pas.
3. Ouvrir le fichier et autoriser l'installation d'applications inconnues
   si Android le demande.

Android 7 ou plus récent.

## Se connecter

Il faut un compte sur le serveur Navidrome : l'adresse du serveur,
l'identifiant et le mot de passe sont demandés au premier lancement.
L'adresse doit commencer par `https://`.

## Mettre à jour

Quand une nouvelle version est publiée, l'application l'indique au
lancement : « Aller sur Git » ouvre cette page. Installer le nouvel APK
par-dessus l'ancien : la connexion, les playlists et les statistiques sont
gardées.

## Android Auto

L'application n'étant pas sur le Play Store, Android Auto la masque par
défaut. Dans l'application Android Auto du téléphone : toucher une dizaine
de fois « Version » pour activer le mode développeur, puis ⋮ → Paramètres
pour les développeurs → cocher « Sources inconnues ».
