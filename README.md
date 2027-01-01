# EFROBOT — Cartes PCB KiCad du robot et des PAMI

Conceptions **KiCad** des cartes électroniques de l'équipe **EFROBOT** pour la **Coupe de France de Robotique** : la carte principale du robot, construite autour d'une **Nucleo-L476RG**, et les cartes des **PAMI** construites autour de modules **Seeed XIAO**.

![KiCad](https://img.shields.io/badge/KiCad-314CB0?logo=kicad&logoColor=white&style=for-the-badge)
![STM32](https://img.shields.io/badge/STM32L476-03234B?logo=STMicroelectronics&logoColor=white&style=for-the-badge)
![XIAO](https://img.shields.io/badge/Seeed%20XIAO-8CC63F?style=for-the-badge)

<p align="center">
  <img src="docs/images/pcb-robot.jpg" alt="Carte PCB du robot EFROBOT avec sa Nucleo-L476RG" width="640" />
</p>

<p align="center"><em>Carte du robot fraîchement gravée, avec la Nucleo-L476RG qu'elle accueille.</em></p>

## Les deux cartes

| Dossier | Carte | Contenu |
| --- | --- | --- |
| [`pcb-robot/`](pcb-robot/) | Carte principale du robot | Projet KiCad complet : schéma, PCB, feuilles moteurs / pont en H / encodeurs, modèles 3D |
| [`pcb-pami/`](pcb-pami/) | Cartes des PAMI | Archives des projets KiCad XIAO, versions 1 à 3 |

## Carte du robot

Carte d'interface et de puissance qui accueille une **Nucleo-L476RG** (STM32L476) et distribue ses signaux vers les actionneurs et capteurs du robot :

- **Motorisation** : drivers pas à pas **TMC2209**, breakout **A4988**, pont en H pour moteurs à courant continu, modèle 3D du **DRV8871**
- **Encodeurs** : connecteurs dédiés pour le retour de position
- **Alimentation** : entrée batterie **12 V** protégée par fusibles, rails **5 V** et **3,3 V**, arrêt d'urgence
- **Connectique** : connecteurs pour moteurs, encodeurs et périphériques du robot

Le code bas niveau qui tourne sur le STM32 est dans [EFROBOT/STM32_EFROBOT](https://github.com/EFROBOT/STM32_EFROBOT), et l'unité principale Raspberry Pi dans [EFROBOT/robot-main](https://github.com/EFROBOT/robot-main).

## Cartes des PAMI

Les PAMI sont les petits robots autonomes de fin de match. Leurs cartes sont construites autour de modules **Seeed XIAO** ; les projets KiCad sont conservés en archives dans [`pcb-pami/archives/`](pcb-pami/archives/), de la première version à la V3. Décompresser l'archive de la version voulue pour ouvrir le projet dans KiCad.

## Structure du dépôt

```text
.
├── docs/
│   └── images/               # photos des cartes
├── pcb-robot/
│   ├── kicad/                # projet KiCad : schéma, PCB, feuilles annexes
│   ├── lib/
│   │   └── 3d-models/        # modèles STEP (Nucleo, TMC2209, DRV8871)
│   └── production/           # fichiers de fabrication
└── pcb-pami/
    └── archives/             # projets KiCad XIAO zippés, V1 à V3
```

## Ouvrir le projet robot

Ouvrir `pcb-robot/kicad/STM32_KICAD.kicad_pro` dans KiCad. Les feuilles hiérarchiques `moteurs`, `ponth` et `encodeurs` décrivent respectivement la motorisation, le pont en H et les encodeurs.
