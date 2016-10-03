
# Portage du code

Un code est a priori fonctionnel pour le quad H107L. L'objectif est de porter ce code pour H107D. 

La majorité du code doit être normalement fonctionnelle.

Les modifications a apporter :
 * Envoi de la tension de la batterie à la télécommande
 * Sélection de la fréquence de la caméra par rapport aux infos envoyées par la télécommande 
 * La communication avec le chip A7105 semble maintenant être réalisée en SPI 4 wires alors qu'avant c'était en 3 wires 
 * Générer un code d'identification unique

Les modifications qui seraient un gros plus mais a faire dans un deuxième temps :
 * Chargement du code en pasant par la télécommande (comme pour le H501S)
 * Changement des parametres de vols en passant par la télécommande
 * Sélection du mode de vol à l'armement 
 
Les modifications qui devraient être faite pour être plus propre
 * A7105 :
  * Initialisation :
   * Changer l'initialisation du registre A7105_01_MODE_CONTROL à 0x62 (comme pour la télécommande)
   * Changer l'initialisation du registre A7105_04_FIFOII à 0x00 (FPM doivent être à 0 pour une trame de 16 octets)
   * Changer l'initialisation du registre A7105_17_DELAY_II à 0x40 (Recommandé dans la doc) 
   * Changer l'initialisation du registre A7105_1E_ADC à 0xC3 (Recommandé dans la doc et envoyé par la télécommande )   
   * Changer l'initialisation du registre A7105_27_BATTERY_DET à 0x00 (Désactivation du batterie détection et envoyé par la télécommande)
   * Changer l'initialisation du registre A7105_2B_CPC à 0x03 (Recommandé dans la doc et envoyé par la télécommande)
   * Changer l'initialisation du registre A7105_2C_XTAL_TEST à 0x01 (Recommandé dans la doc et envoyé par la télécommande)
   * Changer l'initialisation du registre A7105_2D_PLL_TEST à 0x45 (Recommandé dans la doc et envoyé par la télécommande)
   * Changer l'initialisation du registre A7105_2E_VCO_TEST_I à 0x18 (Recommandé dans la doc et envoyé par la télécommande)
   * Changer l'initialisation du registre A7105_30_IFAT à 0x01 (Recommandé dans la doc et envoyé par la télécommande)
  * IF Filter Bank Calibration procedure : 
   * Ajouter une vérification FBC pour savoir quand c'est terminé
   * Ensuite vérifier le flag
  * VCO Bank Calibration & VCO Current Calibration semblent être écrit avec les pieds
   * Attention, pas sur que le Current calibration servent a grand chose... Dans le code de la télécommande, ils positionnent les registres 0x24 et 0x25 à 0 pour être en auto. Peut être faire la même chose.
  * Discovery packet : il faudrait normallement attendre au moins 15ms cf (§3.1.1.2 http://www.jimhung.co.uk/wp-content/uploads/2014/11/HubsanX4_ProtocolSpec_v1.txt)
  * Initialiser counter dans rx_x4.c
  * waitTRXCompletion : Plutot que de lire un registre, il est normallement possible d'utiliser la pin GIO1 pour savoir quand le message a été envoyé.
 
Les trucs a creuser :
 * Durant la phase de calibration de l'IF filter bank, le code change le mode du A7105 en STANDBY alors que ça devrait être PLL. Chnager le code pour vérifier que ça fonctionne.
 * A quoi sert la pin de liaison CKO entre le MINI54 et le A7105. L'initialisation varie en fonction des codes que j'ai trouvé
 * Initialisation : handset positionne A7105_13_PLL_V à 0x00. Dans la doc c'est proposé 0x02. Dans le commentaire de Jim'Hung : Autofrequency Compensation
 * Comment est réaliser la calibration dnas bradwii
 