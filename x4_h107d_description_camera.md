
# Description 

La caméra communique à l'aide d'une nappe avec la carte délectronique.

Su cette nappes, 5 signaux sont présents. DU coté de la caméra , ils sont notés :

| Notation caméra | Signification |
| --- | --- |
| - | GND |
| + | +3.0V |
| S0 | SPI MOSI |
| S1 | SPI /CS |
| S2 | SPI CLK |

Les tests suivants ont été réalisés en appliquant la procédure suivante :
  * Démarrage de la télécommande 
  * Mise en route du X4 
  * Communication établi
  * Dans menu --> fréquence : changement de fréquence

En se branchant sur la nappe (au niveau de la soudure avec la carte principale), on obtient les signaux suivants (Lorsqu'on sélectionne la fréquence 5745 sur la télécommande) :

![H107D  global comm with camera](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_camera_global.png "H107D global comm with camera")

Ce qu'on peut noter :  Trois trames sont envoyées. La deuxième trame est envoyée au bout de 3ms et la troisième à 7.6ms.
  
En zoomant sur la premiere trame (Le trois trames sont identiques ) :

![H107D  first trame comm with camera](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/eln_camera_trame_1.png "H107D first trame with camera")

On en déduit :
  * Liaison SPI Mode 0 (CPOL = 0, CPHA = 0) (Acquisition sur front montant de l'horloge)
  * L'horloge fait un cycle en 11uS, soit une fréquence de fonctionnement d'environ 100kHz.
  * 25 coups d'horloge pour chaque trame !

  
Ci dessous, les trames envoyées pour chaque fréquence :

| Fréquence | Trame | Partie Fixe | Partie 1 | Partie 2 | Partie Fixe | 
| --- | --- | --- | --- | --- | --- |
| 5725 | 0b1000101010100011110100010 | 100010 | 1010100 | 011110 | 100010 | 
| 5730 | 0b1000100100100111110100010 | 100010 | 0100100 | 111110 | 100010 | 
| 5735 | 0b1000101111000000001100010 | 100010 | 1111000 | 000001 | 100010 | 
| 5740 | 0b1000100011000100001100010 | 100010 | 0011000 | 100001 | 100010 | 
| 5745 | 0b1000101001000010001100010 | 100010 | 1001000 | 010001 | 100010 | 
| 5750 | 0b1000100110000110001100010 | 100010 | 0110000 | 110001 | 100010 | 
| 5755 | 0b1000101100000001001100010 | 100010 | 1100000 | 001001 | 100010 | 
| 5760 | 0b1000100000000101001100010 | 100010 | 0000000 | 101001 | 100010 | 
| 5765 | 0b1000101011111101001100010 | 100010 | 1011111 | 101001 | 100010 | 
| 5770 | 0b1000100101111011001100010 | 100010 | 0101111 | 011001 | 100010 | 
| 5775 | 0b1000101110111111001100010 | 100010 | 1110111 | 111001 | 100010 | 
| 5780 | 0b1000100010111000101100010 | 100010 | 0010111 | 000101 | 100010 | 
| 5785 | 0b1000101000111100101100010 | 100010 | 1000111 | 100101 | 100010 | 
| 5790 | 0b1000100111011010101100010 | 100010 | 0111011 | 010101 | 100010 | 
| 5795 | 0b1000101101011110101100010 | 100010 | 1101011 | 110101 | 100010 | 
| 5800 | 0b1000100001011001101100010 | 100010 | 0001011 | 001101 | 100010 | 
| 5805 | 0b1000101010011101101100010 | 100010 | 1010011 | 101101 | 100010 | 
| 5810 | 0b1000100100011011101100010 | 100010 | 0100011 | 011101 | 100010 | 
| 5815 | 0b1000101111101111101100010 | 100010 | 1111101 | 111101 | 100010 | 
| 5820 | 0b1000100011101000011100010 | 100010 | 0011101 | 000011 | 100010 | 
| 5825 | 0b1000101001101100011100010 | 100010 | 1001101 | 100011 | 100010 | 
| 5830 | 0b1000100110101010011100010 | 100010 | 0110101 | 010011 | 100010 | 
| 5835 | 0b1000101100101110011100010 | 100010 | 1100101 | 110011 | 100010 | 
| 5840 | 0b1000100000101001011100010 | 100010 | 0000101 | 001011 | 100010 | 
| 5845 | 0b1000101011001101011100010 | 100010 | 1011001 | 101011 | 100010 | 
| 5850 | 0b1000100101001011011100010 | 100010 | 0101001 | 011011 | 100010 | 
| 5855 | 0b1000101110001111011100010 | 100010 | 1110001 | 111011 | 100010 | 
| 5860 | 0b1000100010001000111100010 | 100010 | 0010001 | 000111 | 100010 | 
| 5865 | 0b1000101000001100111100010 | 100010 | 1000001 | 100111 | 100010 | 
| 5870 | 0b1000100111110010111100010 | 100010 | 0111110 | 010111 | 100010 | 
| 5875 | 0b1000101101110110111100010 | 100010 | 1101110 | 110111 | 100010 | 

Analyse d'une trame :

  * TRAME[0-5] - 6 bits - Fixe pour toutes les fréquences : 0b100010
  * TRAME[6-12] - 7 bits - REVERSE((21 - 3 * (Freq - 5725) / 5 ) % 128)
  * TRAME[13-18] - 6 bits - 
    * Si Freq < 5765  REVERSE( 60 + ((Freq-5725) / 5) * 2 + 1 - Freq % 2 )
    * Si Freq >= 5765 REVERSE( 60 + ((Freq-5725) / 5 - 1) * 2 + Freq % 2 )
  * TRAME[19-24] - 6 bits - Fixe pour toutes les fréquences : 0b100010

Exemple Frequence 5755 :
  * TRAME[0-5] : 0b100010
  * TRAME[6-12] :
    * (21 - 3 * (Freq - 5725) / 5 ) % 128 = 3 
    * REVERSE( 3 ) = 1100000
  * TRAME[13-18] - 7 bits - 
    * 60 + ((Freq-5725) / 5 - 1) * 2 + Freq % 2 = 72
    * REVERSE( 72 ) = 001001
  * TRAME[19-24] : 0b100010
  * Total : 0b100010 1100000 001001 100010
  
Exemple Frequence 5860 :
  * TRAME[0-5] : 0b100010
  * TRAME[6-12] :
    * (21 - 3 * (Freq - 5725) / 5 ) % 128 = 68
    * REVERSE( 68 ) = 0010001
  * TRAME[13-18] - 7 bits - 
    * 60 + ((Freq-5725) / 5 - 1) * 2 + Freq % 2 = 112
    * REVERSE( 112 ) = 000111
  * TRAME[19-24] : 0b100010
  * Total : 0b100010 0010001 000111 100010

