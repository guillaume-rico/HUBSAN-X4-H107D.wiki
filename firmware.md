
# Firmware

Attention, le firmware actuelle ne fournit aucune amélioration par rapport au firmware d'origine.

De plus, les flips ne sont plus gérés.

# Pré requis

http://www.rcgroups.com/forums/showthread.php?t=2278850

Pour flasher le firmware, il vous faut :

 * Un ST Link V2 mini 
   * Et son Driver : http://www.st.com/web/en/catalog/tools/PF260219#
 * Keil software/API
   * Main IDE/compiler (mdk512.exe) : https://www.keil.com/demo/eval/arm.htm
   * API for Cortex-M-device : http://www2.keil.com/mdk5/legacy/
 * Flashtool : https://github.com/veloeb/SWD-Hacking/archive/master.zip

# Installation driver

Pour le ST Link V2 , il est nécéssaire d'installer des driver sur votre PC.

Ils sont disponible ici :http://www.st.com/en/embedded-software/stsw-link009.html
 
# Procédure Effacement

Procédure : https://github.com/hackocopter/JD385_Documentation/tree/master/Quad%20Firmware%20Flashing 

Le CORTEX est protégé en lecture / écriture. Il est nécéssaire de supprimer cette protection avant de comencer.

Ouvrir Keil , "Project" --> "Open Project"

![Open project](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_1.png)

Sélectionner jxdhack :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_2.png)

Brancher le Quad et l'alimenter avec une batterie.

Cliquer sur "Debug" :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_3.png)

Puis dans comùmand line : "INCLUDE Mini51flashtools.ini" :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_4.png)

Un boite à outil s'ouvre, cliquer sur "Show COnfig" :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_5.png)

Les infos conercernant le chip s'affichent :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_6.png)

Cliquer sur Chip Erase :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_7.png)

Les infos s'affichent conercernant le bon effacement :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_8.png)

Cliquer sur "Write Std Config" :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_9.png)

Des erreurs s'affichent, mais ça ne semble pas très grave... :

![Select](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firmware/flash_0.png)

# Chargement du nouveau firmware 

Ourvir le projet dans keil.

Recompiler le projet :

![](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firm_1.png)

Connecter votre H107D avec le ST-LINK puis cliquer sur "Load" :

![](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/firm_2.png)

