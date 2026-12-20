# Mettre à jour le firmware sur le Terrans Indutry OnStep V5

## Introduction

Ces notes décrivent comment mettre à jour le firmware sur le Terrans Indutry OnStep V5.

## Avec Arduino

### Paramètrage de l'application (phase 1)
Pour commencer, ajouter les cartes utiles pour la mise à jour du firmware (et du serveur web)
- Au démarrage de l'application et à faire une seul fois
- cliquer sur "Fichier" --> "Préférences..."

![Menu](./img/image1.png 'cliquer sur "Fichier" --> "Préférences..."')


- Dans la boite de dialogue, cliquer sur l'icone du champs "URL de gestionnaire de cartes ..." :

![Boite de dialogue](./img/image2.png)

- Puis, dans la nouvelle boite de dialogue, ajouter les lignes suivantes : `http://arduino.esp8266.com/stable/package_esp8266com_index.json` et `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`

![Lignes à ajouter](./img/image3.png)

- et cliquer sur "OK".

### Récupérer les librairies (phase 2)
- cliquer sur le l'icone "Gestionnaire de le bibliothèque", puis installer les librairies
-- EspSoftwareSerial (version 8.1.0)
-- Rtc By Makuna (version 2.5.0) 

![Librairie](./img/image4.png)


### Récupérer les carte (phase 3)
- cliquer sur le l'icone "Gestionnaire des carte", puis installer les cartes
-- esp32 (version 2.0.17)
-- esp8226 (version 3.1.2) 

![Librairies](./img/image4b.png)

## Configuration pour le firmware

- Eteindre le boitier.

- Brancher le cable USB du boitier à l'ordinateur

![Boitié](./img/image7.jpeg)

- appuyer sur bouton (bien caché) "firmware upload", puis en gardant appuyé ce bouton, allumer le boitier. Garder le bouton appuyé 2 ou 3 secondes (voire 5, ça ne change rien...) et relacher.

- Le boitier est prêt pour la mise à jour du firmware.

- Dans Arduino, Ouvrir le fichier "OnStepX.ino"

- Ensuite dans le menu "Outil", vérifier et/ou choisir la carte "ESP32 Dev Module"

![Carte ESP32 Dev Module](./img/image5.png)

- Choisir le port de connexion.

- Vérifier aussi les autres paramètres (surtout "Flash size" et "Upload speed") comme présentés ci après

![Autres paramètres](./img/image6.png)

- Puis téléverser.

## Configuration pour le serveur web

- Eteindre le boitier.

- Brancher le cable USB du boitier à l'ordinateur

- Allumer le boitier; attendre quelques secondes (10 secondes pour le plaisir...)

- Le boitier est prêt pour la mise à jour du firmware.

- Dans Arduino, Ouvrir le fichier "SmartWebServer.ino"

- Il faut rester dans la configuration suivante :

![configuration](./img/image10.png)

- Dans la fenetre "Moniteur série", que l'on peut ouvrir avec l'icone en haut à droite

![Moniteur série](./img/image8.png)

- Saisir la commande :hF#:ESPFLASH# avec 9600 baud, Le texte suivant doit s'afficher :
![Texte de controle](./img/image8.png)

- à partir de là, 1 seule minute pour les actions suivantes (à préparer en amont si possible)

- Ensuite dans le menu "Outil", vérifier et/ou choisir la carte "esp8266" --> "LOLIN(WeMos) D1 R1"

- Choisir le port de connexion.

- Les autres paramètres sont : `Upload Speed : 115200`, `Flash Size : 4MB (FS:2MB OTA:~1019KB)` et `Erase Flash : All Flash Contents`

- Bascule vers la nouvelle carte :

![configuration](./img/image11.png)

- Puis téléverser.