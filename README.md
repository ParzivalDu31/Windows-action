# Windows-action

Ce dépôt contient `BLOCK.py`, un script Python qui bloque temporairement les entrées clavier et souris pendant 10 secondes.

## Prérequis

- Windows
- Python 3
- Les bibliothèques `pyautogui` et `pynput`

## Lancement

```sh
python -m pip install pyautogui pynput
python BLOCK.py
```

**Attention :** pendant l’exécution, le clavier et la souris ne répondent pas. Fermez ou enregistrez votre travail avant de lancer le script et gardez un moyen de reprendre le contrôle de l’ordinateur. N’activez pas son lancement automatique sur une machine utilisée par d’autres personnes.
