# Soil Analysis Tool

**Python · PyQt6 · Géotechnique** &nbsp; / &nbsp; [English](README.md)

J’ai développé cette application de bureau pendant un stage de recherche à l’Université Laval. Elle permet de saisir une seule fois les propriétés d’un échantillon de sol pour estimer sa conductivité hydraulique et son tassement au dégel. Chaque onglet affiche les valeurs intermédiaires pour que les chercheurs puissent vérifier les étapes du calcul.

[Reproduire l’exemple](#exemple) · [Consulter les équations](formulas/) · [Voir le calcul du tassement](docs/thaw-consolidation.png)

![Calcul de la conductivité hydraulique avec une masse volumique du sol gelé de 1 850 kg/m³](docs/hydraulic-conductivity.png)

## Lancer l’application

À la racine du projet, créez un environnement virtuel avec `python -m venv .venv`. Activez-le avec `.\.venv\Scripts\Activate.ps1` dans PowerShell ou `source .venv/bin/activate` sous macOS ou Linux. Utilisez `python3` pour créer l’environnement au besoin.

```sh
python -m pip install -r requirements.txt
python main.py
```

## Exemple

Dans l’onglet **Hydraulic Conductivity**, sélectionnez les paramètres suivants et laissez la case **Use custom results** décochée.

| Champ de l’interface | Paramètre | Valeur à saisir |
| --- | --- | ---: |
| Clay content | Teneur en argile | 40 % |
| Frozen bulk density | Masse volumique du sol gelé | 1850 kg/m³ |
| Effective vertical stress | Contrainte verticale effective | 150 kPa |
| Specific gravity of solids | Densité relative des solides | 2.7 |

1. Cliquez sur **Calculate**. Le premier onglet affiche `kv = 1.97e-08`.
2. Ouvrez le deuxième onglet. Vérifiez que les quatre valeurs ont été reprises, puis cliquez de nouveau sur **Calculate**.
3. Le [panneau des résultats](docs/thaw-consolidation.png) indique un tassement total de **19,79 %**. Les trois composantes valent 4,11 %, 0,00 % et 15,68 %.

Ces valeurs illustrent le fonctionnement de l’application avec Python 3.12 et PyQt6. La validation scientifique des résultats nécessite des données de référence indépendantes.

## Suivre le calcul dans le code

- [Fenêtre principale](ui_main.py) — Les deux onglets partagent les paramètres de l’échantillon.
- [Conductivité hydraulique](pages/Hydro/page_hydro.py) — L’interface vérifie les valeurs, convertit les unités et sélectionne le modèle. L’exemple utilise les [équations fondées sur la teneur en argile](formulas/hydraulique/FormulaClay.py).
- [Consolidation au dégel](pages/tassement/page_tassement.py) — L’application calcule les propriétés intermédiaires du sol, puis [additionne les composantes du tassement](formulas/tassement/formule_calculer_tassement.py).

[Graphe des dépendances](docs/deps.svg)

<details>
<summary>Notes de développement et création de l’exécutable Windows</summary>

Certains tests de `test.py` utilisent une ancienne interface de calcul. Par exemple, `CalculTassements` prend désormais le paramètre `ei_star` et renvoie quatre valeurs. Certains cas d’erreur ouvrent aussi des boîtes de dialogue Qt. La suite de tests échoue actuellement.

Pour créer l’exécutable Windows à partir du point d’entrée actuel, lancez ces commandes dans l’environnement virtuel activé.

```powershell
python -m pip install pyinstaller
python -m PyInstaller --onefile --windowed main.py
```

La compilation cible `dist/main.exe`. L’ancien fichier `app.spec` fait référence au point d’entrée précédent.

</details>
