# Aperçu

Si un microprocesseur ESP8266 est utilisé pour la balance CG, une fonction WiFi avec une page Web graphique est intégrée. Jusqu'à trois cellules de pesée sont prises en charge ; les réglages s'effectuent facilement via la page Web. L'affichage est éventuellement réalisé à l'aide d'un écran OLED. Il existe des fonctions avancées telles que des poids virtuels, la sauvegarde de modèles, etc. via la page Web.

# Montage

En fonction de la plage de mesure souhaitée, les cellules de pesée peuvent être dimensionnées selon vos souhaits ; elles sont disponibles de 1 à 200 kg. Les cellules peuvent être de différentes tailles. Les transducteurs de cellule de pesée doivent contenir une puce HX711. Un Node MCU V1.0 avec puce ESP8266 est recommandé comme processeur.

## Liste du matériel :

Materiel|Conf Minimal|Conf avec écran|conf avec Ecran et mesure batterie|Integration dans un PCB|
:--|:--:|:--:|:--:|:--:|
1x [NodeMcu ESP8266 CP2102](https://www.amazon.fr/RUIZHI-D%C3%A9veloppement-Wireless-Compatible-Micropython/dp/B0CLXZG25B/ref=sr_1_15?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=KEZ33L548CX4&dib=eyJ2IjoiMSJ9.YJ8SHKKxM_ZrYaA6WltlRyMF34DbEU0l-g_J0LCQu5VS9bU1WQzErFPs4I_-qPt2SssMddeJ84U8Sr1nj5Bc9CTNZJIJbTCGBMa8KT0faZduApdSBmZ_qhUixk_huV7Z79EZtouBgkWgLec56R0Zmt9zbfg0mR6-yZAXuMClksttqmn57_wsYb2wPM1wBylh_iPdtswqwohbIzIxmZMhs8EtcyR-tOYhJqs_bYQuvKKYFapqRku9AuxtWNgh7ARYdjvc1IKDTGssCLsAqQz41kd-t47pV-ykffz_fhSuGGI.9H9-Uyh_yY6qcVyTqfjIJ1UYVm6XAO4jhwWbmBXQFfs&dib_tag=se&keywords=nodemcu+esp8266+V1&nsdOptOutParam=true&qid=1731598978&sprefix=nodemcu+esp8266+v1%2Caps%2C253&sr=8-15) |X|X|X|X|
3x [Loadcell + HX711 AD Module](https://www.amazon.fr/%C3%A9lectronique-portable-cellules-capteurs-Raspberry/dp/B076PYX5DW/ref=sr_1_5?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1LZATK530Q3PY&dib=eyJ2IjoiMSJ9.joHAo40SGPSCx3v9tGKH5nIm65d-ALjLMbHu2iop_2QcDFtFwqO0bkyNkKXjEFE1_eqS_kJC61YM1Z6A0F5fO3d9vvnrU6jZ95kjKjPjuB2nV4GxcXKFZmf-yKqm8Sb72xHcg_FYpvTDSiimlORGMKuS3g5whoNz0C16KxDQR-_hN32Bc7sQA1c1bNhiK85P8Z-7ch1CUVXE_CE69kqZdkf3Sl6tErR1pmygXx5Go-qFvdc8wm0fQmRCNsHO0Y_J0SuXbzysoM3-XQOShNg7_pXzDiY7yrdZexNDWd6JGGU.CtPsigbXQ64D_djRUTXWDcsbc_0PAAWhpVW25_FsLEw&dib_tag=se&keywords=load+cell&nsdOptOutParam=true&qid=1731599116&sprefix=load+cell%2Caps%2C141&sr=8-5) |X|X|X|X|
1x [OLED Display 1.3" 4Pin I2C White](https://www.amazon.fr/Generic-SSH1106-%C3%89cran-Arduino-Raspberry/dp/B07Z8XY39N/ref=sr_1_8?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1WZYXDATHJ6WG&dib=eyJ2IjoiMSJ9.JrHy7btYOT19u9AxqFcG7ZZ4BYRuM4ZSKfzZbHXO187oybepN7S24YtQyrP1vEj4PgumTR9wb_sGna64AJVQ6mDHScd0BqeCFaWa_HUOJBUV-xsUAgVBW7E74F_7OptMGrrOEx1YI7JhGaBKvyMDD7b5qRPgPXhKh-TufbVp5MziI36nme_Ci8sXcYUbZv8uw1eKEqw42GIq0_EO_KKiuZ-XQmAKbEx-O3WPQMMrqqWpmup4VuF4CWDCftMJFF7UISu1bbSrimWnXu_C_0k76BkeJpWnkoouL7rm1iE_GsA.O20uDlEJ8aXiEhwXP6Q2GiTeKt0tw4Ptu99BDphqgv4&dib_tag=se&keywords=OLED+Display+1.3&nsdOptOutParam=true&qid=1731599203&sprefix=oled+display+1.3%2Caps%2C222&sr=8-8) ||X|X|X|
1x [Metall Film Resistor 10k 1%](https://www.aliexpress.com/item/100pcs-1-4W-1R-22M-1-Metal-film-resistor-100R-220R-1K-1-5K-2-2K/32847096736.html?spm=2114.search0604.3.1.1ff530c2WP491F&s=p&ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_10059_10884_317_10887_10696_100031_321_322_10084_453_10083_454_10103_10618_431_10307_537_536_10134,searchweb201603_2,ppcSwitch_0&algo_expid=5b45da6d-ef50-42bf-9243-883fe4708342-0&algo_pvid=5b45da6d-ef50-42bf-9243-883fe4708342) |||X|X|
1x [Metall Film Resistor 20k 1%](https://www.aliexpress.com/item/100pcs-1-4W-1R-22M-1-Metal-film-resistor-100R-220R-1K-1-5K-2-2K/32847096736.html?spm=2114.search0604.3.1.1ff530c2WP491F&s=p&ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_10059_10884_317_10887_10696_100031_321_322_10084_453_10083_454_10103_10618_431_10307_537_536_10134,searchweb201603_2,ppcSwitch_0&algo_expid=5b45da6d-ef50-42bf-9243-883fe4708342-0&algo_pvid=5b45da6d-ef50-42bf-9243-883fe4708342) |||X|X|
1x [régulateur de tension L7805](https://www.amazon.fr/L7805-R%C3%A9gulateur-tension-LM7805-Stabilisateur/dp/B09336LG31/ref=sr_1_20?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=JOHHUTZ233LS&dib=eyJ2IjoiMSJ9.RfGWKD6RLli2Pth4d319acNI_RlR-Sqsfr2VmPLe14DuKk-BXXHTriFYM5WIRGRrdu2sCEkh0TuNSN586PTxouF9pOpSTxrehLXacyKce4tPhVz2bn1GLYsCbpgTlaD0LwaoOm5a0aUJDG7lOfjlaVsPO6vO8oklW_s6ZwcpWd_1uh20abBC-va0fdXnT1fACtTL29d3QZK2yweRQrukTqPZZkjQrVlpJavETQ4fU1gzOxO49Gu-LtFGNv7MoW1-4iQ82eHuvgn3vaigfaF19pvJhfiLUXI-IxtHzT7hBe4.aqMTVicA3IMwo4ChzcAIaTlwE3BUsUcH3DNwor8YkIo&dib_tag=se&keywords=r%C3%A9gulateur+de+tension+5v+L7805&nsdOptOutParam=true&qid=1731600584&sprefix=r%C3%A9gulateur+de+tension+5v+l7805%2Caps%2C99&sr=8-20) ||||X|
2x [Diode 1N4001](https://www.amazon.fr/ALLECIN-1N4001-Redresseur-Redressement-Rectifier/dp/B0CKRLTNLB/ref=sr_1_1_sspa?dib=eyJ2IjoiMSJ9.xphUSACVnnlGsbq9vyTpiUeJmWqADw3Agi6kHinbVQfE6ccxzbuS2CfCAceCDCb1rITFwQQ2UP_wMvENOR54o_qKaX2mcspvubcPK0ox3jpadPZpt7dDxmu1jJ-uLL6GD1cb4d9px_mGAgVhKPYvBk3N5Ga9NFhnZ7hP34nNIAJ_J236PqHuANv7NC6SVhfypQBCABOL9icrBcB3ImR7g7QizIL7gOPO4d-pbX-azogg5qO_jsfqaPPjIFWCGPd7zkH17bSaoLOsnSuhUsWeX3Veo9fgA3oMDGC7hAc4Shw.orJYVR_WEzHFXZqktUp2D6hnCXy3wBZ9oLoM_OSiiz0&dib_tag=se&keywords=1N4001&nsdOptOutParam=true&qid=1731668258&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)||||X|
1 lot [barrettes femelles](https://www.amazon.fr/AZ-Delivery-Lot-barrettes-femelles-performance/dp/B09Z6X2DVR/ref=sr_1_10?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=2CSHYN5D2KUUR&dib=eyJ2IjoiMSJ9.CRTqMZxNceGXDbdx3BP_VyF-vRtTv5pts_BYqeWPZbIlGt3MezsN5Yx5AmqNv3wOnNvRLgyuQPmxwZvBgO8yReWi3aPpz8OtXKq6POKtv0nsa_9XR8Knif88RtwFg7zbguDhe6JTmCz6V1YC_paMmPS4CQpXVBF4mHiOaaSJp9Mt0sQBhqG5CxlNzEdforTeBALGrPjSsmjpdnKM61WeZXmWFXCvZ5pffbZZSXMBXpjlxGa4iBR3nShrVoveg4L9qKjsai4KFRkVSs7WpCdY3IQ26Q0SH9BSSE8fGepaXLs.Lm4m577sE10pOBbNLnZEV1jDCjaECF27g9PX-f6FZvI&dib_tag=se&keywords=female+pin+header&nsdOptOutParam=true&qid=1731695035&sprefix=femelle+pin+header%2Caps%2C66&sr=8-10) Optionnel  ||||X| 


***

# Electronique

## Conf Minimal

L'électronique est soudée ensemble selon le schéma suivant :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/Fritzing/CG_scale_schema_ESP8266_Mini_.png)

Selon l'implémentation mécanique choisi, si seulement deux cellules de pesée sont requises, la cellule no 3 est omis.

## Conf Ecran

L'électronique est soudée ensemble selon le schéma suivant :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/Fritzing/CG_scale_schema_ESP8266_OLED_display.png)

Selon l'implémentation mécanique choisi, si seulement deux cellules de pesée sont requises, la cellule no 3 est omis.

## Mesure batterie

L'électronique est soudée ensemble selon le schéma suivant :

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/Fritzing/CG_scale_schema_ESP8266.png)

Si seulement deux cellules de pesée sont requises, la cellule no 3 est omis.
Si la mesure de tension n'est pas nécessaire, les deux résistances R1 et R2 peuvent être omises. 
Si d'autres résistances sont utilisées, les valeurs doivent être ajustées dans les paramètres.

Comme alimentation, par exemple : un LiPo 1S ou 2S peut être utilisé. Les résistances R1 et R2 doivent être dimensionnées en fonction de la tension d'alimentation maximale. Le tableau suivant vous aidera à choisir :

max. Spannung | R1 | R2
-- | -- | --
9.9V | 20K | 10K
6.6V | 10K | 10K
3.3V | - | -

Certaines cartes sont déjà équipées de diviseurs de tension ou de résistances en série, ce qui peut fausser la mesure de tension. Un coup d’œil au schéma de la carte respective vous aidera.

Les résistances ont généralement une tolérance de 5 %, l'affichage de la tension peut donc varier ultérieurement. Pour augmenter la précision, mesurez les résistances (dessoudées) avec un multimètre et notez les valeurs efficaces.

## Version PCB

Cette version intègre l'ESP8266, les HX711, un régulateur de tension qui permet un plus grand choix de batterie.
Le calcul des résistances est légèrement diffèrent car il faut tenir compte de la résistance interne de la diode D1.
Le HX711 et l'ESP8266 seront monter sur des supports ou pas à vous de voir.

On trouve dans le commerce deux largeur pour les ESP8266. Ce PCB est compatible des deux largeurs.

[ESP8266 largeur 26mm](https://www.amazon.fr/AZDelivery-NodeMCU-ESP8266-d%C3%A9veloppement-Development/dp/B06Y1LZLLY/ref=sr_1_1_sspa?dib=eyJ2IjoiMSJ9.IM0hqJW1c1bLGI3L9RFDTmQr87FDlf-3LM5dZXcF2jVJsLJ3f47XO3WC0-UJuVpzIU3CgoDdhI1HHOsUZgfJi3W6wf9hgPjSl4K8UvJmaj1BR2E8_XwgdNK7tKVdosLFa1SXUeMAUpLCxq-HU1KVnKQ3attn1Cpl5nlH9beDuxHzM32wAc2map_0Ryeldf8SBej0-1yG7L7RWgGQB4hkL5rkd3fQpmzN_KJg2H3kkyaimClohhrqNhVkjtt_bei6pmM8a2yP5BL1YwWSo3sLFWanE14HA0Q41V9E3PrlFpo.XC46CgWA02j2YMSv0CVeT-RBQ8KmeFq6OorV1njxXjk&dib_tag=se&keywords=ESP%2B8266&nsdOptOutParam=true&qid=1732317572&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)

![](https://github.com/ZINKTiti/CG_scale-ESP8266/blob/master/Doc/img_All/ESP8266_26mm.jpg)

[ESP8266 largeur 31mm](https://www.amazon.fr/DUBEUYEW-d%C3%A9veloppement-Internet-Micropython-Nouvelle/dp/B0B4DWS9C5/ref=sr_1_9?dib=eyJ2IjoiMSJ9.IM0hqJW1c1bLGI3L9RFDTmQr87FDlf-3LM5dZXcF2jVJsLJ3f47XO3WC0-UJuVpzIU3CgoDdhI1HHOsUZgfJi3W6wf9hgPjSl4K8UvJmaj1BR2E8_XwgdNK7tKVdosLFa1SXUeMAUpLCxq-HU1KVnKQ3attn1Cpl5nlH9beDuxHzM32wAc2map_0Ryeldf8SBej0-1yG7L7RWgGQB4hkL5rkd3fQpmzN_KJg2H3kkyaimClohhrqNhVkjtt_bei6pmM8a2yP5BL1YwWSo3sLFWanE14HA0Q41V9E3PrlFpo.XC46CgWA02j2YMSv0CVeT-RBQ8KmeFq6OorV1njxXjk&dib_tag=se&keywords=ESP+8266&nsdOptOutParam=true&qid=1732317572&sr=8-9)

![](https://github.com/ZINKTiti/CG_scale-ESP8266/blob/master/Doc/img_All/ESP8266_31mm.jpg)

**Je vous recommande fortement de souder les fils des capteur HX711 directement sur le PCB**

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/Fritzing/CG_scale_schema_ESP8266_PCB.png)

Vous trouverez l'ensemble des typons pour le PCB [ICI](https://github.com/ZINKTiti/CG_scale-1/tree/master/Doc/Fritzing/Production%20PCB)

Vous pouvez aussi extraire les fichiers au format SVG ou Gerber étendu en installant [FRITZING](https://fritzing.org/) et en ouvrant le fichier [CG_scale_schema_ESP8266_PCB.fzz](https://github.com/ZINKTiti/CG_scale-1/tree/master/Doc/Fritzing)

Une simplification de ce PCD pourrait être envisagé mais il demande une modification des settings
Pour cela dans le fichier [settings_ESP8266.h](https://github.com/ZINKTiti/CG_scale-1/blob/4951511ca70f8681d6a32b57f49e70810b5bc2c5/settings_ESP8266.h#L48)

Les lignes suivante doivent être modifié : 

<code>
#define PIN_LOADCELL1_DOUT            D6
#define PIN_LOADCELL1_PD_SCK          D5
#define PIN_LOADCELL2_DOUT            D2
#define PIN_LOADCELL2_PD_SCK          D1
#define PIN_LOADCELL3_DOUT            D7
#define PIN_LOADCELL3_PD_SCK          D0
</code>

## Version PCB Optimiser

:warning: ATTENTION :warning: |
:--:|
**Cette version réduit le nombre de strap mais demande une modification du code.**|

Voici le PCB pour la balance:

![](https://github.com/ZINKTiti/CG_scale-1/blob/master/Doc/Fritzing/CG_scale_schema_ESP8266_PCB_Optimise.png)

Pour ce PCB il faudrait modifier des settings de la façon suivante avant de loader le firmware dans le PCB
[settings_ESP8266.h](https://github.com/ZINKTiti/CG_scale-1/blob/4951511ca70f8681d6a32b57f49e70810b5bc2c5/settings_ESP8266.h#L48)

<code>
#define PIN_LOADCELL1_DOUT            D1
#define PIN_LOADCELL1_PD_SCK          D0
#define PIN_LOADCELL2_DOUT            D6
#define PIN_LOADCELL2_PD_SCK          D5
#define PIN_LOADCELL3_DOUT            D8
#define PIN_LOADCELL3_PD_SCK          D7
</code>










































