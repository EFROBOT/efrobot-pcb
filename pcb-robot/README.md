# PCB Robot — Carte principale STM32

Carte principale du robot **EFROBOT** pour la Coupe de France de Robotique, conçue sous **KiCad** autour d'une **Nucleo-L476RG**.

<p align="center">
  <img src="../docs/images/pcb-robot.jpg" alt="Carte PCB du robot EFROBOT avec sa Nucleo-L476RG" width="640" />
</p>

## Contenu

```text
pcb-robot/
├── kicad/            # STM32_KICAD.kicad_pro / .kicad_sch / .kicad_pcb
│                     # feuilles moteurs, ponth, encodeurs, encoder
├── lib/
│   └── 3d-models/    # modèles STEP : Nucleo-L476RG, TMC2209, DRV8871
└── production/       # fichiers de fabrication
```

## Fonctions de la carte

- Accueil de la **Nucleo-L476RG** et distribution de ses signaux
- Drivers pas à pas **TMC2209** et breakout **A4988**
- Pont en H pour moteurs à courant continu
- Connecteurs encodeurs pour le retour de position
- Alimentation batterie **12 V** protégée par fusibles, rails **5 V** et **3,3 V**, arrêt d'urgence

Ouvrir `kicad/STM32_KICAD.kicad_pro` dans KiCad pour consulter le schéma et le routage.

Code bas niveau associé : [EFROBOT/STM32_EFROBOT](https://github.com/EFROBOT/STM32_EFROBOT).
