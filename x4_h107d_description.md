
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

Ci dessous, les trames envoyées pour chaque fréquence :

| Fréquence | Trame 1 Octets 1 | Trame 1 Octets 2 | Trame 1 Octets 3 | Trame 2 Octets 1 | Trame 2 Octets 2 | Trame 2 Octets 3 | Trame 3 Octets 1 | Trame 3 Octets 2 | Trame 3 Octets 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5725 | 138 | 163 | 209 | 69 | 81 | 232 | 162 | 168 | 244 |
| 5730 | 137 | 39 | 209 | 68 | 147 | 232 | 162 | 73 | 244 |
| 5735 | 139 | 192 | 49 | 69 | 224 | 24 | 162 | 240 | 12 |
| 5740 | 136 | 196 | 49 | 68 | 98 | 24 | 162 | 49 | 12 |
| 5745 | 138 | 66 | 49 | 69 | 33 | 24 | 162 | 144 | 140 |
| 5750 | 137 | 134 | 49 | 68 | 195 | 24 | 162 | 97 | 140 |
| 5755 | 139 | 1 | 49 | 69 | 128 | 152 | 162 | 192 | 76 |
| 5760 | 136 | 5 | 49 | 68 | 2 | 152 | 162 | 1 | 76 |
| 5765 | 138 | 253 | 49 | 69 | 126 | 152 | 162 | 191 | 76 |
| 5770 | 137 | 123 | 49 | 68 | 189 | 152 | 162 | 94 | 204 |
| 5775 | 139 | 191 | 49 | 69 | 223 | 152 | 162 | 239 | 204 |
| 5780 | 136 | 184 | 177 | 68 | 92 | 88 | 162 | 46 | 44 |
| 5785 | 138 | 60 | 177 | 69 | 30 | 88 | 162 | 143 | 44 |
| 5790 | 137 | 218 | 177 | 68 | 237 | 88 | 162 | 118 | 172 |
| 5795 | 139 | 94 | 177 | 69 | 175 | 88 | 162 | 215 | 172 |
| 5800 | 136 | 89 | 177 | 68 | 44 | 216 | 162 | 22 | 108 |
| 5805 | 138 | 157 | 177 | 69 | 78 | 216 | 162 | 167 | 108 |
| 5810 | 137 | 27 | 177 | 68 | 141 | 216 | 162 | 70 | 236 |
| 5815 | 139 | 239 | 177 | 69 | 247 | 216 | 162 | 251 | 236 |
| 5820 | 136 | 232 | 113 | 68 | 116 | 56 | 162 | 58 | 28 |
| 5825 | 138 | 108 | 113 | 69 | 54 | 56 | 162 | 155 | 28 |
| 5830 | 137 | 170 | 113 | 68 | 213 | 56 | 162 | 106 | 156 |
| 5835 | 139 | 46 | 113 | 69 | 151 | 56 | 162 | 203 | 156 |
| 5840 | 136 | 41 | 113 | 68 | 20 | 184 | 162 | 10 | 92 |
| 5845 | 138 | 205 | 113 | 69 | 102 | 184 | 162 | 179 | 92 |
| 5850 | 137 | 75 | 113 | 68 | 165 | 184 | 162 | 82 | 220 |
| 5855 | 139 | 143 | 113 | 69 | 199 | 184 | 162 | 227 | 220 |
| 5860 | 136 | 136 | 241 | 68 | 68 | 120 | 162 | 34 | 60 |
| 5865 | 138 | 12 | 241 | 69 | 6 | 120 | 162 | 131 | 60 |
| 5870 | 137 | 242 | 241 | 68 | 249 | 120 | 162 | 124 | 188 |
| 5875 | 139 | 118 | 241 | 69 | 187 | 120 | 162 | 221 | 188 |

### Trame 3

La trame 3 est égal à la trame 2 en décallant les bits à droite de 1 et en ajoutant 1 au début.

Par exemple pour la fréquence 5745 :

| Calcul | Octets 1 | Octets 2 | Octets 3 |
| --- | --- | --- | --- |
| Trame 2 | 69 | 33 | 24 |
| En binaire | 01000101 | 00100001 | 00011000 |
| Décalage de 1 + 1 | 10100010 | 10010000 | 10001100 |
| En décimale | 162 | 144 | 140 |






