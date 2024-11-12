# Aperçu

Si un microprocesseur ESP8266 est utilisé pour la balance CG, une fonction WiFi avec une page Web graphique est intégrée. Jusqu'à trois cellules de pesée sont prises en charge ; les réglages s'effectuent facilement via la page Web. L'affichage est éventuellement réalisé à l'aide d'un écran OLED. Il existe des fonctions avancées telles que des poids virtuels, la sauvegarde de modèles, etc. via la page Web.

# Montage

En fonction de la plage de mesure souhaitée, les cellules de pesée peuvent être dimensionnées selon vos souhaits ; elles sont disponibles de 1 à 200 kg. Les cellules peuvent être de différentes tailles. Les transducteurs de cellule de pesée doivent contenir une puce HX711. Un Node MCU V1.0 avec puce ESP8266 est recommandé comme processeur.

Liste du matériel :

* 1x [OLED Display 1.3" 4Pin I2C White](https://www.aliexpress.com/item/1-3-Inch-OLED-Module-White-Color-128X64-OLED-LCD-LED-Display-Module-1-3-IIC/32844104782.html?spm=a2g0s.9042311.0.0.2d694c4dpt13y0) (optional)
* 1x [NodeMcu ESP8266 CP2102](https://www.aliexpress.com/item/New-Wireless-module-NodeMcu-Lua-WIFI-Internet-of-Things-development-board-based-ESP8266-with-pcb-Antenna/1967836272.html?spm=2114.search0104.3.280.484563a8cswkJr&ws_ab_test=searchweb0_0,searchweb201602_3_10065_10068_319_10059_10884_317_10887_10696_321_322_10084_453_10083_454_10103_10618_10307_537_536_10902_10134,searchweb201603_57,ppcSwitch_0&algo_expid=8ffca336-38fc-429c-9530-e23d73a407b9-37&algo_pvid=8ffca336-38fc-429c-9530-e23d73a407b9&transAbTest=ae803_3)
* 3x [Loadcell + HX711 AD Module](https://www.aliexpress.com/item/1kg-2kg-3kg-5kg-10kg-20kg-Weighing-Sensor-Load-Cell-Weight-Sensor-Electronic-Kitchen-Scale-HX711/32863297220.html?spm=a2g0s.9042311.0.0.2d694c4dpt13y0)
* 1x [Metall Film Resistor 10k 1%](https://www.aliexpress.com/item/100pcs-1-4W-1R-22M-1-Metal-film-resistor-100R-220R-1K-1-5K-2-2K/32847096736.html?spm=2114.search0604.3.1.1ff530c2WP491F&s=p&ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_10059_10884_317_10887_10696_100031_321_322_10084_453_10083_454_10103_10618_431_10307_537_536_10134,searchweb201603_2,ppcSwitch_0&algo_expid=5b45da6d-ef50-42bf-9243-883fe4708342-0&algo_pvid=5b45da6d-ef50-42bf-9243-883fe4708342) (optional)
* 1x [Metall Film Resistor 20k 1%](https://www.aliexpress.com/item/100pcs-1-4W-1R-22M-1-Metal-film-resistor-100R-220R-1K-1-5K-2-2K/32847096736.html?spm=2114.search0604.3.1.1ff530c2WP491F&s=p&ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_319_10059_10884_317_10887_10696_100031_321_322_10084_453_10083_454_10103_10618_431_10307_537_536_10134,searchweb201603_2,ppcSwitch_0&algo_expid=5b45da6d-ef50-42bf-9243-883fe4708342-0&algo_pvid=5b45da6d-ef50-42bf-9243-883fe4708342) (optional)