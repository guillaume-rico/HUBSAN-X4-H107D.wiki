
# A7105

Ce chip réalise la communication entre la télécommande et le drone. Il est présent en émetteur sur la télécommande et en recepteur dans le drone (pas tout a fait exacte car une info passe dans l'autre sens : Tension batterie drone)

L'analyse est basée sur différentes source d'information :
  * Le code de bradwii porté pour X4 : https://github.com/goebish/bradwii-X4.git
  * L'analyse des trames réalisées que je réalise 
  * Le reverse de Jim'Ung (Mais qui est basé sur les échanges dans la télécommande) : http://www.jimhung.co.uk/?p=1349
  * Le code implenté dans deviationTx

 
Reverse engineering de la communication entre le chip de la télécommande et le A7105 présent dans la télécommande : 
http://www.jimhung.co.uk/?p=1349

La même chose mais evec un autre quad :
https://github.com/alvarop/protox

Une librairie python pour piloter un X4 :
https://github.com/chpatrick/hubsan

Le thread rcgroups d'analyse du protocle
http://www.rcgroups.com/forums/showthread.php?t=1773853     

# Initialisation

On commence par reseter le chip et lui envoyer un numéro d'identification.

Selon la doc, il est nécéssaire de réaliser 3 opérations au démarrage :
1. VCO Current Calibration (Standby or PLL mode) is used to find adequate VCO current.
2. VCO Bank Calibration (PLL mode) is used to select best VCO frequency bank for the calibrated frequency.
3. IF Filter Bank Calibration (Standby or PLL mode) is used to calibrate IF filter bandwidth and center frequency.


Ils donnent ensuite les procédure pour chacune des commandes a réaliser.

## Reset et adresse

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 0 | Write Reg | A7105_00_MODE | 0x00 | Reset du chip |
| 1 | Write Reg | A7105_06_ID_DATA | 0x5H 0xHH 0xHH 0xHH | Id du A7105 (doit commencer par un A ou 5 selon la doc). Dans Bradwii X4 : 0x55201041 |

## Initialisation des registres 

Dans le code de Bradwii, seuls les registres modifiés par rapport à l'état de reset sont envoyés.

Dans le reverse de Jim'Ung , le chip renvoi tous les registres mêmes ceux non modifiés

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 2 | Write Reg | A7105_01_MODE_CONTROL | 0x63 | 0x40 : Envoi des données par la ligne SDIO - Auto RSSI On - 0x20 Auto IF Filter - Data filter Off - WWSE à 0 - FMT à 0 - 0x02 Fifo activée - 0x01 ADC measurement On |
| 3 | Write Reg | A7105_03_FIFOI (0x03) | 0x0f | Page 69 : Taille de la FiFo : 16 octets |
| 4 | Write Reg | A7105_0D_CLOCK | 0x05 | GRC : Don't care - Systeme clock 0x01 (Recommandation datasheet) - CGS 0 - XS 1 |
| 5 | Write Reg | A7105_0E_DATA_RATE | 0x04 | Data rate : a creuser |
| 6 | Write Reg | A7105_15_TX_II | 0x2b | PDV : 0b01 (Shall be !) - FD 0x0b 32MHz -> Fdev 186kHz |
| 7 | Write Reg | A7105_18_RX | 0x62 | RSXM 0b11 (Shall be !) - FC Off - RXDI Non-Inverted - DMG 0 (Shall be !) - BWS 1 (Recommandé) - ULS 0 : Up side band |
| 8 | Write Reg | A7105_19_RX_GAIN_I | 0x80 | MVGS 1 (Recommandé) - Le reste à 0 (Recommandé) |
| 9 | Write Reg | A7105_1C_RX_GAIN_IV | 0x0A | Inutilisé mais doit être positionné selon la doc (0x0A) ! |
| 10 | Write Reg | A7105_1F_CODE_I | 0x07 | Voir plus bas |
| 11 | Write Reg | A7105_20_CODE_II | 0x17 | Voir plus bas |
| 12 | Write Reg | A7105_29_RX_DEM_TEST_I | 0x47 | DCM 0b10 - MLP 0b00 (Shall be !) - SLF 0b111 (Shall be !) |

###  1F CODE_I

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Code I | W | -- | MCS | WHTS | FECS | CRCS | IDL | PML1 | PML0 |
| Reset   | -- | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| Bradwii |  0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 |

CRCS -- > 1 
CRC select.
[0]: Disable. [1]: Enable.

IDL --> 0 :
ID code length select. Recommend IDL= [1].
[0]: 2 bytes. [1]: 4 bytes.

###  20 CODE_II

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Code II | W | -- | DCL2 | DCL1 | DCL0 | ETH1 | ETH0 | PMD1 | PMD0 |
| Reset | --  | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| Bradwii | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 1 |

DCL --> 0b001 :
Demodulator DC estimation average mode. Recommend DCL[2:0] = [001]

ETH [1:0] --> 0b01 :
ID code error tolerance. Recommend ETH = [01].
[00]: 0 bit, [01]: 1 bit. [10]: 2 bits. [11]: 3 bits.

PMD [1:0] --> 0b11 :
Preamble pattern detection length.
[00]: 0bit. [01]: 4bits. [10]: 8bits. [11]: 16bits.

## IF Filter Bank Calibration procedure

La procédure dans la documentation (page 63) est la suivante

1. Initialize all control registers (refer to A7105 reference code).
2. Set MFBS = 0 for auto calibration.
3. Set A7105 in PLL mode.
4. Set FBC= 1 (02h).
5. The maximum calibration time for this calibration is about 256us.
6. FBC is auto clear after calibration done.
7. User can read calibration flag (FBCF, 22h) to check pass or fail.
8. User can read FB [3:0] (22h) to get the auto calibration value.

Le step 2 est déjà fait. Lors de l'initialisation, le registre A7105_22_IF_CALIB_I (0x22) a le bit MFBS positionné à 0 par défaut. 

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 3 | Strobe | A7105_STANDBY 0xA0 | NA | On passe en stand by . Normallement c'est en PLL qu'on doit passer |
| 4 | Write Reg | A7105_02_CALC | 0x01 | FBC : 1 IF Filter Bank calibration enable |

Il faut normallement lire le registre FBC pour savoir quand c'est terminé.

Dans le code de la télécommande, ils ont les étapes suivantes :
| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 6 | Read Reg | A7105_02_CALC | NA | Vérification de FBC |
| 7 | Read Reg | A7105_22_IF_CALIB_I | NA | Etat de FBFC |

Je ne comprend pas pouquoi ils ajoutent les deux étapes suivantes :
| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 8 | Write Reg | A7105_22_IF_CALIB_I | 0x13 | Ils passent la calibration en manuelle. |
| 9 | Write Reg | A7105_23_IF_CALIB_II | 0x3B | Et définissent la nouvelle valeur de déviation |


Le reste des trames envoyés dans le code de bradwii n'est aps vraiment comprehensible...

| 15 | Write Reg | A7105_0F_PLL_I | 0x00 |  |
| 16 | Write Reg | A7105_02_CALC | 0x02 |  |
| 17 | Write Reg | A7105_0F_PLL_I | 0xA0 |  |
| 18 | Write Reg | A7105_02_CALC | 0x02 |  |
| 19 | Strobe | A7105_STANDBY 0xA0 | NA | |


## VCO Bank Calibration procedure

1. Initialize all control registers (refer to A7105 reference code).
2. Set MVBS= 0 for auto calibration.
3. Set A7105 in PLL mode.
4. Set VBC= 1 (02h). 
4.1 Set VCO tuning upper threshold voltage VH and lower threshold voltage VL. The recommended
voltage is VTH [2:0] = [111], VTL[2:0] = [011].
5. The maximum calibration time for VCO Bank Calibration is about 240 us (4 * PLL settling time).
6. VBC is auto clear after calibration done.
7. User can read calibration flag (VBCF, 25h) to check pass or fail.
8. User can read VB [2:0] (25h) to get the auto calibration value.

Réalisé par Bradwii :

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 4 | Write Reg | A7105_02_CALC | 0x02 |  |

Pas d'attente rien ...

Dans la télécommande c'est mieux :

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 4 | Write Reg | A7105_02_CALC | 0x02 |  |
| 5 | Read Reg | A7105_02_CALC | NA | Vérification de VBC |

En théorie : 

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 3 | Strobe | A7105_PLL 0xB0 | NA | On passe en PLL. (Normallement déjà fait) |
| 4 | Write Reg | A7105_02_CALC | 0x02 | VBC : 1 : VCO Bank calibration enable (Auto clear when done). |
| 4.1 | Write Reg | A7105_26_VCO_SBCAL_II | 0x37 | VBC : 1 : VCO Bank calibration enable (Auto clear when done). Valeur par défaut au reset |
| 5 | Read Reg | A7105_02_CALC | NA | Vérification de VBC |
| 5 | Read Reg | A7105_25_VCO_SBCAL_I | NA | Vérification de VBCF |

## VCO Current Calibration procedure

Dans la télécommnade, ils ne réalisent pas cette opération.
Dans l'initialisation des registres, il positionne le chip en AUTO.

Alors que cette procédure permet de réaliser une pseudo calibration manuelle.

1. Initialize all control registers (refer to A7105 reference code).
2. Set MVCS= 1 for manual calibration.
3. Set VCOC[3:0] = [0011] (24h).

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 3 | Strobe | A7105_PLL 0xB0 | NA | On passe en PLL. (Normallement déjà fait) |
| 4 | Write Reg | A7105_02_CALC | 0x04 | VCC : 1 : VCC Current calibration enable (Auto clear when done). |
| 5 | Write Reg | A7105_24_VCO_CURCAL | 0x03 | On définit les valeurs de VCO |

# Binding 

Pour cette partie, j'utilise uniquement le code de Bradwii. 

En résumé la procédure est la suivante :

Discovery Packet

    * While 1 
        * Strobe STAND_BY
        * Changement de channel pour la réception (dans l'ordre 0x14, 0x1E, 0x28, 0x32, 0x3C, 0x46, 0x50, 0x5A, 0x64, 0x6E, 0x78, 0x82)
        * Strobe RX
            * Si on attend depuis plus 8ms à cette fréquence, on passe à la fréquence suivante
            * Si la machine d'état est en TRX (TRER = 1 du registre A7105_00_MODE), on passe à la fréquence suivante (Ce n'est normallement pas possible...)
                * Sinon, on lit le registre de reception
                    * Si le premier octet est 0x01 alors, on a recu une trame et on quitte la boucle
    * On enregistre le numéro du channel (deuxième octet)

Handshake 1 : 
    
    * While 1 
        * On construit un nouveau paquet a envoyer :
            * Octet 0 : 0x02
            * Octet 1 : Channel précédement sauvegardé;
            * Octet 6 : 0x08;
            * Octet 7 : 0xe4;
            * Octet 8 : 0xea;	
            * Octet 9 : 0x9e;
            * Octet 10 : 0x50;
            * Octet 15 : Checksum;
        * On envoi le paquet construit
        * On lit le registre de reception 
            * Si le paquet reçu commence par 0x03, on quite la boucle 
    * On construit ensuite le paquet qui commence par 0x04 
        * On prépare l'envoi le paquet construit
        * On change de fréquence en utilisant la fréquence définie dans le premier paquet
        * On envoi le paquet
    * Sauvegarde l'ID 

Handshake 2 :

Un échange de paquet : 1 envoyé par la télécommande et un envoyé par le quad 

A ce moment là la télécommande met à jour sa puissance. Il faut peut être faire la même chose dans le drone.

Handshake 3 :

Echange de paquet entre le quad et la télécommande : 19 paquets en tout 

Finalisation : on active le CRC

# Flight controll data