
# Description

Ci-dessous une vue de dessus du drone avec l'impantation des moteurs et leur numérotation :

![H107D Top View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/X4_H107D_TOP_VIEW_COMMENT.jpg "H107D Top View")

La vue de dessous :

![H107D Bottom View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/X4_H107D_BOTTOM_VIEW_COMMENT.jpg "H107D Bottom View")

# Carte électronique

## Carte de controle 

Description détaillée de la composition de la carte électronique :

[Analyse détaillée de la carte](x4_h107d_description_electronic)

![H107D electronic board top View](https://raw.githubusercontent.com/wiki/guillaume-rico/HUBSAN-X4-H107D/img/description-X4/electronic_board_top.jpg "H107D electronic board top View")

### Lecture de la tension 

Sur mon drone, j'ai appliqué une tension connue avec un générateur de tension, et j'ai comparé avec la tension sur l'écran :

| Tension appliquée (Volt) | Tension à l'écran (Volt) | Led Clignottent |
| --- | --- | --- |
| 4.211 | 4.0 | Non |
| 4.2 | 3.9 | Non |
| 4.1 | 3.8 | Non |
| 4.0 | 3.7 | Non |
| 3.9 | 3.6 | Non |
| 3.8 | 3.5 | Non |
| 3.7 | 3.4 | Non |
| 3.6 | 3.3 | Non |
| 3.5 | 3.2 | Non |
| 3.5 | 3.2 | Non |
| 3.47 | 3.2 | Oui |
| 3.4 | 3.1 | Oui |

On peut noter un offset de 0.2V et un déclenchement du clignottement des leds vers 3.5V.

## Caméra

[Analyse détaillée de la communication avec la caméra](x4_h107d_description_camera)
