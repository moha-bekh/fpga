# fpga

Projets FPGA sur la Digilent Basys 3 (Artix-7, `xc7a35tcpg236-1`).

## Organisation

- `constraints/Basys-3-Master.xdc` : broches de la carte (fichier de Digilent).
  À copier dans chaque projet, en décommentant les lignes utiles.
- Un dossier par projet, avec ses sources, son `.xdc` et ses tests.

## Outils

Vivado 2025.2 (ML Standard), openFPGALoader, Icarus Verilog et GTKWave.
L'installation est décrite dans mes dotfiles.

```sh
vivado                               # interface graphique
iverilog -g2012 -o sim.vvp tb.v top.v && vvp sim.vvp   # simuler
openFPGALoader -b basys3 design.bit  # charger, effacé à l'extinction
```

Les fichiers générés par Vivado, dont le projet `.xpr`, ne sont pas suivis par
git : seuls les sources, les contraintes et les scripts `.tcl` le sont.
