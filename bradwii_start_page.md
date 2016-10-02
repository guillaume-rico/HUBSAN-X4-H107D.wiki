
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
  * IF Filter Bank Calibration procedure : 
   * Ajouter une vérification FBC pour savoir quand c'est terminé
   * Ensuite vérifier le flag
  * VCO Bank Calibration & VCO Current Calibration semblent être écrit avec les pieds
   * Attention, pas sur que le Current calibration servent a grand chose... Dans le code de la télécommande, ils positionnent les registres 0x24 et 0x25 à 0 pour être en auto. Peut être faire la même chose.
  * Discovery packet : il faudrait normallement attendre au moins 15ms cf (§3.1.1.2 http://www.jimhung.co.uk/wp-content/uploads/2014/11/HubsanX4_ProtocolSpec_v1.txt)
  * Initialiser counter dans rx_x4.c
 
Les trucs a creuser :
 * Durant la phase de calibration de l'IF filter bank, le code change le mode du A7105 en STANDBY alors que ça devrait être PLL. Chnager le code pour vérifier que ça fonctionne.
 
 