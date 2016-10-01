
# Description générale

Les principaux composants :

| Repère | Nom commercial | Datasheet Lien |
| --- | --- | --- |
| IC1 | MINI54ZAN | https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MINI54ZAN.pdf |
| IC2 | A7105 | https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/A7105.pdf |
| IC3 | MPU-6050 | https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MPU6050.pdf |
| IC4 | XC6206 | https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/XC6206.pdf |
| IC5 | MC3213 | https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MC3213.pdf |

Une vue de dessus :

![H107D electronic board top View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/electronic_board_top.jpg "H107D electronic board top View")

Une vue de dessous :

![H107D electronic board bottom View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/electronic_board_bottom.jpg "H107D electronic board bottom View")

La même chose mais modélisé :

![H107D 3D View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_3D_View.png "H107D 3D View")

![H107D PDF board](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_pdf.png "H107D PDF board")

![H107D board layer bottom](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_layer_bottom.png "H107D board layer bottom")

![H107D board layer top](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_layer_top.png "H107D board layer top")


# Alimentation électrique et connectique

![H107D Power Supply](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_power_supply.png "H107D Power Supply")

La lecture de la tension de la batterie est réalisée à l'aide de deux résistances de 10k, filtrée avec une capacité inconnue.

Le connecteur avec les repères RTC + - ne sert à rien.

Le 3V est créé grâce au composant XC6206 : https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/XC6206.pdf .

Il est marqué 65ZX, donc génère une tension de 3.0V. Courant max de sortie 200mA.


# Microcontrôleur 

Le microcontrôleur est un MINI54ZAN (Cortex M0).

Le câblage semble être le suivant :
Datasheet : https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MINI54ZAN.pdf

Le cablage semble être le suivant :

Attention : Je ne comprend pas pourquoi R13 est présente.

![H107D MINI54ZAN](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_MINI54.png "H107D MINI54ZAN")

Description des pins :

(La description des pins du H107L peut être trouvé sur le site suivant : https://github.com/lgeek/h107_rev)

| Numéro | Utilisation H107D |
| --- | --- |
| 1 | Lecture de la tension de la batterie |
| 2 | RESET : Pin de Reset du microcontrôleur : Connecté au PAD noté R en dessous de la carte |
| 3 | LED1- &  LED3-|
| 4 | Non utilisée |
| 5 | Non utilisée |
| 6 | MC3213 : INT |
| 7 | I2C : SDA |
| 8 | I2C : SCL |
| 9 | MPU-6050 : INT |
| 10 | Non utilisée |
| 11 | A7105 : CKO |
| 12 | Vss |
| 13 | LED5+ |
| 14 | PWM Moteur avant gauche |
| 15 | PWM Moteur arrière gauche |
| 16 | PWM Moteur arrière droite |
| 17 | PWM Moteur avant droite |
| 18 | LED6+ |
| 19 | CAMERA S2 SPI : CLK & SWDCLK : Pin de programmation du chip notée C en dessous de la carte |
| 20 | CAMERA S1 SPI : /CS & SWDIO : Pin de programmation du chip notée D en dessous de la carte |
| 21 | Non utilisée |
| 22 | Non utilisée |
| 23 | CAMERA S0 SPI : MOSI |
| 24 | LED2- & LED4- |
| 25 | Non utilisée |
| 26 | Non utilisée |
| 27 | Non utilisée |
| 28 | Vdd |
| 29 | A7105 : GIO1 |
| 30 | A7105 : SDIO |
| 31 | A7105 : SCK |
| 32 | A7105 : SCS |

# Communication A7105

Datasheet :  https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/A7105.pdf

![H107D A7105](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_A7105.png "H107D A7105")

# Accélérometre 3 Axes MC3213

La vraie question est : pourquoi mettre un deuxieme chip avec des Gyroscopes ? Le MPU-6050 incorpore déjà 3 accéléromètres.  
En regardant l'historique d'Hubsan ils implémentaient le MPU-3050 avant. Celui ne comporte que 3 Gyroscope. Le MPU3050est devenu obsolete et ils ont simplment changé de chip en gardant le même code. Ce n'est qu'une hypothese bien sur.

Datasheet : https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MC3213.pdf

![H107D Gyro](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_mc3213.png "H107D Gyro")

# Accélérometre 3 Axes + Gyroscope 3 Axes : MPU-6050

Datasheet : https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MPU6050.pdf

![H107D MPU-6050](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_MPU-6050.png "H107D MPU-6050")

# Moteurs 

Datasheet MOSFET (Pas forcement exactement le même...) : https://github.com/guillaume-rico/HUBSAN-X4-H107D/raw/master/reverse/MOSFET_122T.pdf

![H107D Motors](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_motor.png "H107D Motors")

# LED

Ils ont choisit de ne pas monter toutes les leds dans le même sens par rapport au MINI 54 !

![H107D Led](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_led.png "H107D Led")
