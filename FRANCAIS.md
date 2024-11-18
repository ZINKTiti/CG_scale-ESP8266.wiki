# Introduction

# TOTO

Balance basée sur Arduino pour peser des modèles réduits d'avions. Relativement peu de composants sont nécessaires et devraient être faciles à recréer, même pour les débutants en électronique. Les fonctions les plus importantes :

* prend en charge les balances avec 2 ou 3 cellules de pesée
* prend en charge ESP8266 (également Wifi Kit 8) et Arduino avec ATmega328, ATmega32u4
* Calibrage automatique basé sur un objet de référence, ce qui signifie qu'il n'y a pas de détermination laborieuse des valeurs de calibrage
* Affichage via écran OLED
* La tension de la batterie peut être mesurée
* Les réglages s'effectuent via un menu via l'interface série
* Avec l'ESP8266, les réglages peuvent également être effectués facilement via la page Web
* Les paramètres sont enregistrés de manière permanente dans l'EEprom et ne doivent pas être reparamétrés après une mise à jour du logiciel
* Seulement quelques composants requis, ce qui rend l'assemblage rapide et facile

# Chapitre

> ## [Montage Mécanique](MECANIQUE-BALANCE-FR)
***
> ## [Montage ESP8266](ESP8266_FR)
> * [Apercu](ESP8266_FR#aper%C3%A7u)
> * [Montage](ESP8266_FR#montage)
> > * [Liste de Matériels](ESP8266_FR#liste-du-mat%C3%A9riel)
> > * [Electronique](ESP8266_FR#electronique)
> > > 1. [Conf Minimal](ESP8266_FR#conf-minimal)
> > > 2. [Conf Ecran](ESP8266_FR#conf-ecran)
> > > 3. [Conf Mesure Batterie](ESP8266_FR#mesure-batterie)
> > > 4. [Conf PCB](ESP8266_FR#version-pcb)
***
> ## [V2.X programation](V2.X_FR)
> * [Solution 1: pyFlasher](V2.X_FR#solution-1--charger-le-firmware-avec-nodemcu-pyflasher)
> * [Solution 2: IDE Arduino](V2.X_FR#solution-2--charger-le-firmware-avec-lide-arduino)
> > 1. [Installer IDE](V2.X_FR#installer-lide-arduino)
> > 2. [Installation des bibliothèques](V2.X_FR#installer-lide-arduino)
> > 3. [Outil install page Web](V2.X_FR#installer-lide-arduino)
> > 4. [Charger le micrologiciel](V2.X_FR#charger-le-micrologiciel)
> > 5. [Mise à jour du micrologiciel](V2.X_FR#mise-à-jour-du-micrologiciel)
***
> ## Manuel d'utilisation
> * [Connection](Connection)
> * [Paramètres Wi-Fi](Paramètres-Wi‐Fi)
> * [Paramètres-mécaniques](Paramètres-mécaniques)