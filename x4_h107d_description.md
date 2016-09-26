
# Description

Ci-dessous une vue de dessus du drone avec l'impantation des moteurs et leur numérotation :

![H107D Top View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/X4_H107D_TOP_VIEW_COMMENT.jpg "H107D Top View")

La vue de dessous :

![H107D Bottom View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/X4_H107D_BOTTOM_VIEW_COMMENT.jpg "H107D Bottom View")

# Carte électronique

## Carte de controle 

Les principaux composants :

| Repère | Nom commercial | Lien |
| --- | --- | --- |
| IC1 | MINI54ZAN | https://github.com/guillaume-rico/raw/master/HUBSAN-X4-H107D.git/reverse/MINI54ZAN.pdf |
| IC2 | A7105 | https://github.com/guillaume-rico/raw/master/HUBSAN-X4-H107D.git/reverse/A7105.pdf |
| IC3 | MPU-6050 | https://github.com/guillaume-rico/raw/master/HUBSAN-X4-H107D.git/reverse/MPU6050.pdf |
| IC4 | XC6206 | https://github.com/guillaume-rico/raw/master/HUBSAN-X4-H107D.git/reverse/XC6206.pdf |
| IC5 | MC3213 | https://github.com/guillaume-rico/raw/master/HUBSAN-X4-H107D.git/reverse/MC3213.pdf |


![H107D 3D View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_3D_View.png "H107D 3D View")

![H107D PDF board](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_pdf.png "H107D PDF board")

![H107D board layer bottom](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_layer_bottom.png "H107D board layer bottom")

![H107D board layer top](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/board_layer_top.png "H107D board layer top")

## Caméra

Le contrôle de la caméra se fait au moyen d'une nappe de 5 fils. 

S0 : MOSI
S1 : /CS
S2 : CLK

Liaison SPI Mode 0 (CPOL = 0, CPHA = 0) (Acquisition sur front montant de l'horloge)

L'horloge fait un cycle en 11uS, soit une fréquence de fonctionnement d'environ 100kHz.

Trois trames sont envoyées. La deuxième trame est envoyée au bout de 3ms et la troisième à 7.6ms.

25 coups d'horloge pour chaque trame !

### Trame 3

La trame 3 est égal à la trame 2 en décallant les bits à droite de 1 et en ajoutant 1 au début.

Par exemple pour la fréquence 5745 :

| Calcul | Octets 1 | Octets 2 | Octets 3 |
| --- | --- | --- | --- |
| Trame 2 | 69 | 33 | 24 |
| En binaire | 01000101 | 00100001 | 00011000 |
| Décalage de 1 + 1 | 10100010 | 10010000 | 10001100 |
| En décimale | 162 | 144 | 140 |






