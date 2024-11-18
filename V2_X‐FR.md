# Solution 1 : Charger le firmware avec NodeMCU pyFlasher

:warning: ATTENTION :warning: |
:--:|
**Si vous avez [optimisé le PCB](ESP8266_FR#version-pcb-optimiser) cette solution ne fonctionne pas car elle ne contien pas la modification du code.**|

A partir de la version V2.x, le firmware est également disponible sous forme de fichier entièrement compilé. Le [Node MCU pyFlasher](https://github.com/marcelstoer/nodemcu-pyflasher/releases/tag/v5.0.0) peut être utilisé pour charger facilement le micrologiciel de la balance CG sur la carte ESP8266. Le logiciel est disponible pour Mac et Windows.

> 1. Téléchargez le [firmware](https://github.com/nightflyer88/CG_scale/releases) compilé (**cgscale_ESP8266_SH1106_128x64.bin**)
> 2. ouvrez le PyFlasher
> 3. connectez l'ESP8266 à l'ordinateur via USB et sélectionnez l'interface appropriée
> 4. sélectionnez le paramètre oui dans le champ efface toutes les données
> 5. téléchargez le firmware
> 6. c'est fait !


> ![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/nodeMCUpyFlasher.png)

Après le premier démarrage de la balance CG, une balance hotspot **CG scale** est générée, avec ce WiFi, vous vous connectez à l'ordinateur. Ouvrez ensuite le navigateur Web et saisissez l'adresse **cgscale.local/update**. Une petite page Web de mise à jour s'ouvre, vous y sélectionnez le système de fichiers **Filesystem**, le fichier **CG_scale.spiffs.bin** et le téléchargement démarre automatiquement. Après la mise à jour, la balance CG redémarre et est désormais prête à l'emploi.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/webupdate.png)

***

# Solution 2 : Charger le firmware avec l'IDE Arduino

Les utilisateurs avancés peuvent également adapter le firmware à leurs propres besoins et apporter des extensions/modifications. Pour ce faire, vous avez besoin de l'IDE Arduino.

## Installer l'IDE Arduino

Pour charger le [firmware](https://github.com/nightflyer88/CG_scale/releases) sur la carte ESP8266, l'[IDE Arduino](https://www.arduino.cc/en/software) est requis. La version 1.x de l'IDE est actuellement recommandée car les outils de téléchargement pour le système de fichiers SPIFFS ou LittleFS ne sont pas encore compatibles avec l'IDE Arduino 2.x. Une fois l'IDE Arduino installé sur l'ordinateur, une nouvelle URL de gestionnaire de carte doit d'abord être ajoutée dans les paramètres.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/arduino_settings.png)

Ajoutez maintenant la ligne suivante : `http://arduino.esp8266.com/stable/package_esp8266com_index.json`

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/board_url.png)

Pour que l'IDE Arduino connaisse la carte ESP8266, celle-ci doit être installée. Pour ce faire, ouvrez le gestionnaire de board :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/board_manager.png)

Recherchez maintenant esp8266 et installez :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/esp8266_boardlib.png)


## Installation des bibliothèques

Il reste maintenant quelques bibliothèques à installer. Pour ce faire, ouvrez le gestionnaire de bibliothèque.

Sketch > Intégrer les bibliothèques > Gérer les bibliothèques...

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/lib_manager.png)

Recherchez maintenant **HX711** et installez la bibliothèque **d'Olav Kallhovd** :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/hx711_lib.png)

Recherchez ensuite **u8g2** et installez la lib d'**Oliver** :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/u8g2_lib.png)

Enfin recherchez **json** et installez la dernière lib (V6.x) de **Benolt Blanchon** :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/json_lib_V2.png)


## Outil de chargement de page Web sur ESP

Pour que la page Web soit chargée sur l'ESP8266, un outil de téléchargement doit être installé dans l'IDE Arduino.
Jusqu'à la version 2.2.2 de CGscale, le système de fichiers SPIFFS était utilisé ; le [téléchargeur du système de fichiers](https://github.com/esp8266/arduino-esp8266fs-plugin/releases) SPIFFS est également requis.
À partir de la version 2.3 de CGscale, le nouveau système de fichiers LittleFS est utilisé. Cela nécessite le [LittleFS Filesystem Uploader](https://github.com/earlephilhower/arduino-esp8266littlefs-plugin) ; les deux outils ne fonctionnent actuellement qu'avec Arduino IDE 1.x. Une fois la dernière version téléchargée et décompressée sous forme de fichier zip, le dossier Arduino Sketchbook doit être ouvert sur l'ordinateur.
Celui-ci se trouve généralement sous **_Documents>Arduino_** et il devrait déjà y avoir un dossier **bibliothèques** et **outils**. Si le dossier outils n'existe pas, il faut le créer. Copiez ensuite le dossier **ESP8266FS** (ou **ESP8266LittleFS**) téléchargé dans les outils.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/esp_tool.png)

L'IDE Arduino doit maintenant être redémarré et l'IDE est préparé.

## Charger le micrologiciel

Téléchargez le dernier [firmware](https://github.com/nightflyer88/CG_scale/releases), décompressez le dossier zip et renommez le dossier en CG_scale, sinon vous recevrez un message d'erreur lors de l'ouverture du fichier du projet.

* Démarrez maintenant l'IDE Arduino et ouvrez le fichier **CG_scale.ino**.
* Connectez ensuite la carte ESP8266 à l'ordinateur via USB et sélectionnez la carte et le port appropriés sous Outils.
* Réglez la taille du flash sur **4M (1M SPIFFS)**.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/esp8266_board.png)

:warning: ATTENTION :warning: |
:--:|
**Si vous avez modifier le [optimisé le PCB](ESP8266_FR#version-pcb-optimiser) penser a modifier le fichier [settings_ESP8266.h](https://github.com/ZINKTiti/CG_scale-1/blob/4951511ca70f8681d6a32b57f49e70810b5bc2c5/settings_ESP8266.h#L48) avec les bonnes valeurs.** |


Le firmware peut maintenant être téléchargé à l'aide de la flèche en haut à gauche. Si le processus de téléchargement s'est terminé sans message d'erreur, vous avez tout fait correctement.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/esp8266_upload.png)

Enfin, la page Web doit être téléchargée. Pour ce faire, sélectionnez **Outils>Téléchargement** de données d'esquisse ESP8266. Une fois le téléchargement terminé, la balance CG est terminée et prête à être utilisée.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/esp8266_dataupload.png)

## Mise à jour du micrologiciel

Si le firmware est mis à jour, une sauvegarde de la base de données du modèle doit être créée avant la mise à jour. Pour ce faire, sélectionnez simplement Sauvegarde dans le menu modèle sur le site Web de la balance CG et le fichier modèle (models.json) sera automatiquement téléchargé. Les paramètres sont conservés et n'ont pas besoin d'être enregistrés.

Pour mettre à jour le micrologiciel, téléchargez simplement le croquis et les SPIFFS sur l'IDE Arduino, comme décrit sous Charger le micrologiciel. Après la mise à jour, restaurez le models.json dans le menu modèle.

A partir de la version V1.2, une mise à jour sans fil via WiFi est également possible. Un port réseau sera alors affiché dans l'IDE Arduino sous Port, sélectionnez-le et téléchargez le firmware comme d'habitude. Si un mot de passe vous est demandé avant la mise à jour, saisissez alors le mot de passe du point d'accès WiFi. En cas de problèmes avec la mise à jour sans fil, effectuez d'abord une réinitialisation matérielle. Si d'autres problèmes surviennent, supprimez le mot de passe du point d'accès WiFi.

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/img_DE/esp8266_OTA_port.png)
