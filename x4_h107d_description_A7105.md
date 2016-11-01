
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

Un échnage de trames (provient du thread http://www.deviationtx.com/forum/protocol-development/1848-new-hubsan-upgraded-version-on-the-way#12552 ) :
http://www.deviationtx.com/media/kunena/attachments/1240/dump.txt

Un extrait de communication (extrait depuis le lien https://github.com/alvarop/protox/blob/master/control.md#flips ) :

https://raw.githubusercontent.com/alvarop/protox/master/processeddata/quad-start-to-expertmode2.decoded.txt

# Initialisation

On commence par reseter le chip et lui envoyer un numéro d'identification.

Ils donnent ensuite les procédure pour chacune des commandes a réaliser.

## Reset et adresse

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 0 | Write Reg | A7105_00_MODE | 0x00 | Reset du chip |
| 1 | Write Reg | A7105_06_ID_DATA | 0x5H 0xHH 0xHH 0xHH | Id du A7105 (doit commencer par un A ou 5 selon la doc). Dans Bradwii X4 (Idem télécommande) : 0x55201041 |

## Initialisation des registres 

Dans le code de Bradwii, seuls les registres modifiés par rapport à l'état de reset sont envoyés.

Dans le reverse de Jim'Ung , le chip renvoi tous les registres mêmes ceux non modifiés.

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 2 | Write Reg | A7105_01_MODE_CONTROL | 0x63 | Voir plus bas |
| - | Write Reg | A7105_02_CALC | 0x00 | Valeur au Reset, ne pas renvoyer |
| 3 | Write Reg | A7105_03_FIFOI | 0x0f | Page 69 : Taille de la FiFo : 16 octets |
| - | Write Reg | A7105_04_FIFOII | 0x40 | Valeur au Reset, ne pas renvoyer (Handset 0xC0) |
| - | Write Reg | A7105_05_FIFO_DATA | ND | A ne pas envoyer |
| - | Write Reg | A7105_06_ID_DATA | ND | A ne pas envoyer |
| - | Write Reg | A7105_07_RC_OSC_I | 0x00 | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_08_RC_OSC_II | 0x00 | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_09_RC_OSC_III | 0x05 | Handset envoi 0x04 ... Il vaut mieux laisser la valeur par défaut |
| - | Write Reg | A7105_0A_CK0_PIN | - | Handset : 0x00 |
| - | Write Reg | A7105_0B_GPIO1_PIN1 | 0x01 | Valeur au Reset : WTR (Wait until TX or RX finished) |
| - | Write Reg | A7105_0C_GPIO2_PIN_II | 0x11 | Pin non utilisée dans le code, ne pas renvoyer |
| 4 | Write Reg | A7105_0D_CLOCK | 0x05 | Voir plus bas. On peux laisser la valeur par défaut, c'est pareil (Handset 0x05) . |
| 5 | Write Reg | A7105_0E_DATA_RATE | 0x04 | Data rate : 256kbps |
| - | Write Reg | A7105_0F_PLL_I | 0x50 | Handset : Sélection d'un channel... |
| - | Write Reg | A7105_10_PLL_II | 0x9E | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_11_PLL_III | 0x4B | Valeur au Reset, ne pas renvoyer  |
| - | Write Reg | A7105_12_PLL_IV | 0x00 | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_13_PLL_V | 0x00 | Bizarre, valeur recommandée : 0x02 (page 21) |
| - | Write Reg | A7105_14_TX_I | 0x16 | Valeur au Reset, ne pas renvoyer |
| 6 | Write Reg | A7105_15_TX_II | 0x2b | PDV : 0b01 (Shall be !) - FD 0x0b 32MHz -> Fdev 186kHz (Handset : idem) |
| - | Write Reg | A7105_16_DELAY_I | 0x12 | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_17_DELAY_II | 0x00 | Recommandé 0x40 |
| 7 | Write Reg | A7105_18_RX | 0x62 | (Handset : idem)  RSXM 0b11 (Shall be !) - FC Off - RXDI Non-Inverted - DMG 0 (Shall be !) - BWS 1 (Recommandé) - ULS 0 : Up side band |
| 8 | Write Reg | A7105_19_RX_GAIN_I | 0x80 | (Handset : idem) MVGS 1 (Recommandé) - Le reste à 0 (Recommandé) |
| - | Write Reg | A7105_1A_RX_GAIN_II | 0x80 | Trop louche ! Internal use ! devrait être positioné 0x0A |
| - | Write Reg | A7105_1B_RX_GAIN_III | 0x00 | Idem : c'est vraiment bizarre...  devrait être positioné 0xB4 |
| 9 | Write Reg | A7105_1C_RX_GAIN_IV | 0x0A | (Handset : idem) Inutilisé mais doit être positionné selon la doc (0x0A) ! |
| - | Write Reg | A7105_1D_RSSI_THOLD | 0x32 | On n'utilise pas le threshold |
| - | Write Reg | A7105_1E_ADC | 0xC3 | A envoyer, valeur recommandée |
| 10 | Write Reg | A7105_1F_CODE_I | 0x07 | (Handset : idem) Voir plus bas , A envoyer : valeur recommandée |
| 11 | Write Reg | A7105_20_CODE_II | 0x17 | (Handset : idem) Voir plus bas , A envoyer : valeur recommandée |
| - | Write Reg | A7105_21_CODE_III | 0x00 | Le whitening est désactivé. Don't care |
| - | Write Reg | A7105_22_IF_CALIB_I | 0x00 | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_23_IF_CALIB_II | 0x00 | Read only ! |
| - | Write Reg | A7105_24_VCO_CURCAL | 0x00 | Auto calibration de VCO current . Recommandé pas clair dans la doc.. Peut être 0x03 |
| - | Write Reg | A7105_25_VCO_SBCAL_I | 0x00 | Voir le registre d'avant |
| - | Write Reg | A7105_26_VCO_SBCAL_II | 0x3B | Valeur au Reset, ne pas renvoyer VTH [2:0] = [111], VTL[2:0] = [011] |
| - | Write Reg | A7105_27_BATTERY_DET | 0x00 | Batterie detect désactivé |
| - | Write Reg | A7105_28_TX_TEST | 0x17 | Valeur au Reset, ne pas renvoyer. TBG 7 , PAC 2 , TXCS 0 : Tx output 0.1dBm |
| 12 | Write Reg | A7105_29_RX_DEM_TEST_I | 0x47 | (Handset : idem) En accord avec le data rate. DCM 0b10 - MLP 0b00 (Shall be !) - SLF 0b111 (Shall be !) |
| - | Write Reg | A7105_2A_RX_DEM_TEST_II | 0x80 | Valeur au Reset, ne pas renvoyer et recommandé dans la doc |
| - | Write Reg | A7105_2B_CPC | 0x03 | Recommandé |
| - | Write Reg | A7105_2C_XTAL_TEST | 0x01 | Recommandé |
| - | Write Reg | A7105_2D_PLL_TEST | 0x45 | Recommandé |
| - | Write Reg | A7105_2E_VCO_TEST_I | 0x18 | Recommandé |
| - | Write Reg | A7105_2F_VCO_TEST_II | 0x00 | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_30_IFAT | 0x01 | Recommandé |
| - | Write Reg | A7105_31_RSCALE | 0x0F | Valeur au Reset, ne pas renvoyer |
| - | Write Reg | A7105_32_FILTER_TEST | - | Valeur au Reset, ne pas renvoyer |

### 0x01 MODE_CONTROL

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mode Control I | W | DDPC | ARSSI | AIF | CD | WWSE | FMT | FMS | ADCM |
| Reset   | - | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Bradwii | - | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| Handset | - | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 |

DDPC (Direct mode data pin control) 1 : In Direct mode, If DDPC=1, MCU delivers / receives raw data of packet via SDIO
pin instead of GIO1 or GIO2 pin.
[0]: Disable. [1]: Enable.

AIF (Auto IF Offset) 1 : RF LO frequency will auto offset one IF frequency while entering RX mode.
[0]: Disable. [1]: Enable.

FMS 1 : Direct/FIFO mode select.
[0]: Direct mode. [1]: FIFO mode.

ADCM Bradwii 1 , handset 0 : ADC measurement enable (Auto clear when done).
[0]: Disable measurement or measurement finished. [1]: Enable measurement.

### 0x04 FIFOII

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FIFO II | W | FPM1 | FPM0 | PSA5 | PSA4 | PSA3 | PSA2 | PSA1 | PSA0 |
| Reset   | - | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| Handset | - | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |

Bradwii laisse la valeur par défaut.

La taille de la FiFo est de 16 octets. Dans la documentation, nous devrions initialiser les registres de la façon suivante :

|TX | RX | Control Registers | | |
| --- | --- | --- | --- | --- |
|FIFO Length (byte) | FIFO Length (byte) | FEP[7:0] (03h) | PSA [5:0] (04h) | FPM [1:0] (04h) |
|1 | 1 | 0x00 | 0 | 0 |
|8 | 8 | 0x07 | 0 | 0 |
|16 | 16 | 0x0F | 0 | 0 |
|32 | 32 | 0x1F | 0 | 0 |
|64 | 64 | 0x3F | 0 | 0 |

Donc pour des trames de 16 octets : FEP : 0x0F , PSA : 0 , FPM : 0. Par défaut FPM est à 0x01.

La valeur envoyée par Handset ne doit servir que dans le cas d'une utilisation "FIFO Extension".

Il me semble qu'on devrait envoyer 0x00.

### 0x0A CK0_PIN

La pin CKO du chip est branchée sur la pin 11 du MINI54.

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CKO Pin Control | W | ECKOE | CKOS3 | CKOS2 | CKOS1 | CKOS0 | CKOI | CKOE | SCKI |
| Reset   | - | 1 | 0 | 1 | 1 | 1 | 0 | 1 | 0 |
| Handset | - | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

ECKOE: External Clock Output Enable for CKOS [3:0]= [0100] ~ [0111].
[0]: Disable. [1]: Enable.

### 0x0D CLOCK

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Clock | R/W | GRC3 | GRC2 | GRC1 | GRC0 | CSC1 | CSC0 | CGS | XS |
| Reset | - | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 1 |
| Bradwii | - | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 1 |

Ça revient au même que le reset !

###  0x1F CODE_I

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Code I | W | -- | MCS | WHTS | FECS | CRCS | IDL | PML1 | PML0 |
| Reset   | -- | -- | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| Bradwii | -- |  0 | 0 | 0 | 0 | 1 | 0 | 1 | 1 |

CRCS -- > 1 
CRC select.
[0]: Disable. [1]: Enable.

IDL --> 0 :
ID code length select. Recommend IDL= [1].
[0]: 2 bytes. [1]: 4 bytes.

###  0x20 CODE_II

| Name | R/W | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Code II | W | -- | DCL2 | DCL1 | DCL0 | ETH1 | ETH0 | PMD1 | PMD0 |
| Reset | -- | --  | 1 | 1 | 1 | 0 | 1 | 1 | 1 |
| Bradwii | -- | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 1 |

DCL --> 0b001 :
Demodulator DC estimation average mode. Recommend DCL[2:0] = [001]

ETH [1:0] --> 0b01 :
ID code error tolerance. Recommend ETH = [01].
[00]: 0 bit, [01]: 1 bit. [10]: 2 bits. [11]: 3 bits.

PMD [1:0] --> 0b11 :
Preamble pattern detection length.
[00]: 0bit. [01]: 4bits. [10]: 8bits. [11]: 16bits.

## Calibration

Selon la doc, il est nécéssaire de réaliser 3 opérations au démarrage :
 1. VCO Current Calibration (Standby or PLL mode) is used to find adequate VCO current.
 2. VCO Bank Calibration (PLL mode) is used to select best VCO frequency bank for the calibrated frequency.
 3. IF Filter Bank Calibration (Standby or PLL mode) is used to calibrate IF filter bandwidth and center frequency.

### IF Filter Bank Calibration procedure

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


Le reste des trames envoyés dans le code de bradwii n'est pas vraiment comprehensible...

| Index | Commande | registre | data | commentaire |
| --- | --- | --- | --- | --- |
| 15 | Write Reg | A7105_0F_PLL_I | 0x00 |  |
| 16 | Write Reg | A7105_02_CALC | 0x02 |  |
| 17 | Write Reg | A7105_0F_PLL_I | 0xA0 |  |
| 18 | Write Reg | A7105_02_CALC | 0x02 |  |
| 19 | Strobe | A7105_STANDBY 0xA0 | NA | |


### VCO Bank Calibration procedure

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

Le step 4.1 est déjà fait lors de l'initialisation.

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

### VCO Current Calibration procedure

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

Pour cette partie, j'utilise le code de Bradwii, et la spec fournit par Jim'Hung .

En résumé la procédure est la suivante :

 1. Level 1 - Discovery
 2. Level 2 - Handshake 1
 3. Level 3 - Session ID
 4. Level 4 - Handshake 2
 5. Level 5 - Tx/Rx Power
 6. Level 6 - Handshake 3
 7. Level 7 - Finalisation

## Exemple 

Vue de la télécommande :

Discovery : 

|   | Temps | R / W | Reg | Cmd | Octet 0 | Octet 1 | Octet 2 | Octet 3 | Octet 4 | Octet 5 | Octet 6 | Octet 7 | Octet 8 | Octet 9 | Octet 10 | Octet 11 | Octet 12 | Octet 13 | Octet 14 | CRC |
| ---  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| remote | 2.376269 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.390276 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.404294 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.418302 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.432304 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.446322 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.460328 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.474334 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x22
| remote | 2.480319 | R | FIFO | 0x45 | 0x02 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x21


Handshake 1 :

|   | Temps | R / W | Reg | Cmd | Octet 0 | Octet 1 | Octet 2 | Octet 3 | Octet 4 | Octet 5 | Octet 6 | Octet 7 | Octet 8 | Octet 9 | Octet 10 | Octet 11 | Octet 12 | Octet 13 | Octet 14 | CRC |
| ---  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| remote | 2.482663 | W | FIFO | 0x05 | 0x03 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x20
| remote | 2.488648 | R | FIFO | 0x45 | 0x04 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x1f

Handshake 2 :

|   | Temps | R / W | Reg | Cmd | Octet 0 | Octet 1 | Octet 2 | Octet 3 | Octet 4 | Octet 5 | Octet 6 | Octet 7 | Octet 8 | Octet 9 | Octet 10 | Octet 11 | Octet 12 | Octet 13 | Octet 14 | CRC |
| ---  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| remote | 2.491072 | W | FIFO | 0x05 | 0x01 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xaa
| remote | 2.497061 | R | FIFO | 0x45 | 0x02 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x17

Handshake 3 :

|   | Temps | R / W | Reg | Cmd | Octet 0 | Octet 1 | Octet 2 | Octet 3 | Octet 4 | Octet 5 | Octet 6 | Octet 7 | Octet 8 | Octet 9 | Octet 10 | Octet 11 | Octet 12 | Octet 13 | Octet 14 | CRC |
| ---  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| remote | 2.497437 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x00 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xaa
| remote | 2.503391 | R | FIFO | 0x45 | 0x0a | 0x01 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x86
| remote | 2.519313 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x01 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa9
| remote | 2.525265 | R | FIFO | 0x45 | 0x0a | 0x02 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x85
| remote | 2.541311 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x02 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa8
| remote | 2.547265 | R | FIFO | 0x45 | 0x0a | 0x03 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x84
| remote | 2.563321 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x03 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa7
| remote | 2.569269 | R | FIFO | 0x45 | 0x0a | 0x04 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x83
| remote | 2.585326 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x04 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa6
| remote | 2.591307 | R | FIFO | 0x45 | 0x0a | 0x05 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x82
| remote | 2.607326 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x05 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa5
| remote | 2.613309 | R | FIFO | 0x45 | 0x0a | 0x06 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x81
| remote | 2.629336 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x06 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa4
| remote | 2.635320 | R | FIFO | 0x45 | 0x0a | 0x07 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x80
| remote | 2.651342 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x07 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa3
| remote | 2.657287 | R | FIFO | 0x45 | 0x0a | 0x08 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x7f
| remote | 2.673348 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa2
| remote | 2.679328 | R | FIFO | 0x45 | 0x0a | 0x09 | 0x08 | 0xf2 | 0x17 | 0x54 | 0x03 | 0x07 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x7e
| remote | 2.695354 | W | FIFO | 0x05 | 0x09 | 0x78 | 0x09 | 0xf2 | 0x17 | 0x54 | 0x00 | 0x62 | 0x16 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0xa1


Flight (Pas de commandes envoyées par la télécommande) :

|   | Temps | R / W | Reg | Cmd | Octet 0 | Octet 1 | Octet 2 | Octet 3 | Octet 4 | Octet 5 | Octet 6 | Octet 7 | Octet 8 | Octet 9 | Octet 10 | Octet 11 | Octet 12 | Octet 13 | Octet 14 | CRC |
| ---  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| remote | 5.233583 | R | FIFO | 0x45 | 0xe0 | 0xff | 0xfe | 0xff | 0xff | 0xff | 0xf2 | 0xff | 0xf2 | 0xff | 0xff | 0xff | 0xf1 | 0x00 | 0x00 | 0x55
| remote | 5.254316 | R | FIFO | 0x45 | 0xe1 | 0x00 | 0x00 | 0x00 | 0x00 | 0x00 | 0x0c | 0xff | 0xb3 | 0xff | 0xdf | 0x03 | 0xfd | 0x2a | 0x00 | 0x59
| remote | 5.273635 | R | FIFO | 0x45 | 0xe0 | 0xff | 0xf6 | 0xff | 0xfc | 0xff | 0xf2 | 0xff | 0xef | 0xff | 0xff | 0x00 | 0x01 | 0x2a | 0x00 | 0x28

 
## Discovery Packet

Format des trames :

<table>
  <tr>
    <td>Octet</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
    <td>11</td>
    <td>12</td>
    <td>13</td>
    <td>14</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Signification</td>
    <td>Handshake State. Discovery Packets start at \x01</td>
    <td>Selected channel ID</td>
    <td colspan="4">Random 4-byte session ID</td>
    <td colspan="9">NULL - unused</td>
    <td>CHECKSUM</td>
  </tr>
</table>

Schéma du Discovery :

![H107 Discovery](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/A7105_discovery.png "H107 Discovery")


 * While 1 
    * Strobe STAND_BY
    * Changement de channel pour la réception (dans l'ordre 0x14, 0x1E, 0x28, 0x32, 0x3C, 0x46, 0x50, 0x5A, 0x64, 0x6E, 0x78, 0x82)
    * Strobe RX
        * Si on attend depuis plus 8ms à cette fréquence, on passe à la fréquence suivante
        * Si la machine d'état est en TRX (TRER = 1 du registre A7105_00_MODE), on passe à la fréquence suivante (Ce n'est normallement pas possible...)
            * Sinon, on lit le registre de reception
                * Si le premier octet est 0x01 alors, on a recu une trame et on quitte la boucle
 * On enregistre le numéro du channel (deuxième octet)

## Handshake 1 : 

Schéma du handshake 1 :

![H107 Handshake 1](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/A7105_Handshake_1.png "H107 Handshake 1")
    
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

## Handshake 2 :

<table>
  <tr>
    <td>Octet</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
    <td>11</td>
    <td>12</td>
    <td>13</td>
    <td>14</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Signification</td>
    <td>Handshake State. Discovery Packets start at \x01</td>
    <td>Selected channel ID</td>
    <td colspan="4">Random 4-byte session ID</td>
    <td>0x03</td>
    <td>0x07</td>
    <td colspan="7">NULL - unused</td>
    <td>CHECKSUM</td>
  </tr>
</table>

![H107 Handshake 2](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/A7105_Handshake_2.png "H107 Handshake 2")

Un échange de paquet : 1 envoyé par la télécommande et un envoyé par le quad 

A ce moment là la télécommande met à jour sa puissance. Il faut peut être faire la même chose dans le drone.

## Handshake 3 :

Handset trame  :

<table>
  <tr>
    <td>Octet</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
    <td>11</td>
    <td>12</td>
    <td>13</td>
    <td>14</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Signification</td>
    <td>0x09</td>
    <td>Selected channel ID</td>
    <td>Incrementing binding state (starting at \x00)</td>
    <td colspan="3">Last 3 bytes of Random Session ID.</td>
    <td>NULL</td>
    <td>Camera Frequency LSB ?</td>
    <td>Camera Frequency MSB ?</td>
    <td colspan="6">NULL - unused</td>
    <td>CHECKSUM</td>
  </tr>
</table>

Quadcopter trame :

<table>
  <tr>
    <td>Octet</td>
    <td>1</td>
    <td>2</td>
    <td>3</td>
    <td>4</td>
    <td>5</td>
    <td>6</td>
    <td>7</td>
    <td>8</td>
    <td>9</td>
    <td>10</td>
    <td>11</td>
    <td>12</td>
    <td>13</td>
    <td>14</td>
    <td>15</td>
  </tr>
  <tr>
    <td>Signification</td>
    <td>0x0A</td>
    <td>Incrementing binding state (starting at \x01).</td>
    <td colspan="4">Random 4-byte session ID</td>
    <td>0x03</td>
    <td>0x07</td>
    <td colspan="6">NULL - unused</td>
    <td>CHECKSUM</td>
  </tr>
</table>

![H107 Handshake 3](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/A7105_Handshake_3.png "H107 Handshake 3")

Echange de paquet entre le quad et la télécommande : 19 paquets en tout 

## Finalisation : 

on active le CRC

# Changement de fréquence (0x40)

(Parametres d'acqusition dans openbench : 5MHz, delay 30000)

Deux trames sont envoyées à 7ms d'écart.

 * Octet 0 : Toujours 0x40 
 * Octet 1 : MSB de la fréquence
 * Octet 2 : LSB de la fréquence
 * Les autres sont les même que pour le fligh controll data
 
| Octet | Fréquence | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| exemple | 5745 | 0x40 | 0x16 | 0x71 | 0x78 | 0x80 | 0x00 | 0x80 | 0x00 | 0x7f | 0x0e | 0x19 | 0x00 | 0x3f | 0x00 | 0x2f | 0xad |
| exemple | 5750 | 0x40 | 0x16 | 0x76 | 0x78 | 0x80 | 0x00 | 0x80 | 0x00 | 0x7f | 0x0e | 0x19 | 0x00 | 0x3f | 0x00 | 0x2f | 0xa8 |
| exemple | 5825 | 0x40 | 0x16 | 0xc1 | 0x78 | 0x80 | 0x00 | 0x80 | 0x00 | 0x7f | 0x0e | 0x19 | 0x00 | 0x3f | 0x00 | 0x2f | 0x5d |
| exemple | 5840 | 0x40 | 0x16 | 0xd0 | 0x78 | 0x80 | 0x00 | 0x80 | 0x00 | 0x7f | 0x0e | 0x19 | 0x00 | 0x3f | 0x00 | 0x2f | 0x4e |

# Flight controll data (0x20)

Avant de faire quoi que ce soit, le H107 attend un certain nombre de commande avec les gaz à 0.

Pour le H107 :

| Octet | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Signification | 0x20 | NULL | Throttle |  NULL | Yaw |  NULL | Pitch | NULL | Roll | Additional Control Flags | 0x19 | NULL | ???? | NULL | ???? | CRC |
| Exemple       | 0x20 | 0x00 | 0x00     | 0x00  | 0x80 | 0x00 | 0x80  | 0x00 | 0x7f | 0x0e                     | 0x19 | 0x00 | 0x3f | 0x00 | 0x2f | 0xcc |


Additional control flag :

A priori, il faut attendre une centaine de commande envoyées evant de pouvoir changer quelque chose :

http://www.deviationtx.com/forum/protocol-development/1848-new-hubsan-upgraded-version-on-the-way#12564


 * Bit 3 : Flip On (1) , Flip Off (0)
 * Bit 5 : Led ON (1) , Led OFF (0)
 
 Signification des bits 12 et 14 
0x3f | 0x00 | 0x2f
0x3f | 0x00 | 0x30
0x3f | 0x00 | 0x2f 5725

# registres reçu par la télécommande 

Le drone envoi deux types de réponses :
 * Une commence par 0xe1 
 * L'autre par 0xe0
 
Les trames sont envoyées toute les 2 millisecondes.
 
Dans les deux cas l'octet 13 représente la tension de la batterie du drone.

| Octet | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Trame 1         | 0xe1 | 0x00 | ???? | 0xff | ???? | 0x00 | ???? | 0x00         | ???? | 0xff         | ???? | ???? | ???? | Batterie Voltage | 0x00 | CRC |
| Trame 1 exemple | 0xe1 | 0x00 | 0x0a | 0xff | 0xf2 | 0x00 | 0x09 | 0x00         | 0x14 | 0xff         | 0xe6 | 0x03 | 0xf9 | 0x1f             | 0x00 | 0x07 |
| Trame 2         | 0xe0 | 0x00 | ???? | 0xff | ???? | 0xff | ???? | 0x00 ou 0xff | ???? | 0x00 ou 0xff | ???? | ???? | ???? | Batterie Voltage | 0x00 | CRC |
| Trame 2 example | 0xe0 | 0x00 | 0x0b | 0xff | 0xf2 | 0xff | 0xe6 | 0xff         | 0xff | 0xff         | 0xff | 0x00 | 0x00 | 0x29             | 0x00 | 0x1a |
| Trame 2 example | 0xe0 | 0x00 | 0x0b | 0xff | 0xf2 | 0xff | 0xe6 | 0x00         | 0x04 | 0x00         | 0x00 | 0x00 | 0x00 | 0x29             | 0x00 | 0x12 |


