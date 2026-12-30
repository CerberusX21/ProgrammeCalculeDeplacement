# Soil Analysis Tool

**Python · PyQt6 · Geotechnical engineering** &nbsp; / &nbsp; [Français](README.fr.md)

I built this desktop application during a research internship at Université Laval. It lets researchers enter a soil sample once and use the same inputs to estimate hydraulic conductivity and settlement during thaw. Both tabs show intermediate values so researchers can trace a result back to the equations.

[Run the example](#example) · [Explore the equations](formulas/) · [See the settlement results](docs/thaw-consolidation.png)

![Hydraulic conductivity calculated with a frozen bulk density of 1850 kg/m³](docs/hydraulic-conductivity.png)

## Run locally

From the root of a local copy, create a virtual environment with `python -m venv .venv`. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux. Use `python3` to create the environment if needed.

```sh
python -m pip install -r requirements.txt
python main.py
```

## Example

In **Hydraulic Conductivity**, select the following inputs. Leave **Use custom results** unchecked.

| Parameter | Value |
| --- | ---: |
| Clay content | 40 % |
| Frozen bulk density | 1850 kg/m³ |
| Effective vertical stress | 150 kPa |
| Specific gravity of solids | 2.7 |

1. Click **Calculate**. The first tab displays `kv = 1.97e-08`.
2. Switch to the second tab. Check that the four inputs carried over, then click **Calculate** again.
3. The [settlement panel](docs/thaw-consolidation.png) shows **19.79%** total settlement, split into three components of 4.11%, 0.00% and 15.68%.

These are example inputs and observed outputs from a run with Python 3.12 and PyQt6. They demonstrate the workflow. Scientific validation requires independent reference data.

## Follow the calculation

- [Window and tabs](ui_main.py) connect the two pages so edits to shared parameters carry across.
- [Hydraulic conductivity](pages/Hydro/page_hydro.py) checks ranges, handles unit conversions and selects a model. The example uses the [clay content equations](formulas/hydraulique/FormulaClay.py).
- [Thaw consolidation](pages/tassement/page_tassement.py) computes intermediate soil properties before [combining the settlement components](formulas/tassement/formule_calculer_tassement.py).

[Dependency graph](docs/deps.svg)

<details>
<summary>Development notes and Windows packaging</summary>

Some tests in `test.py` still use an earlier calculation interface. For example, `CalculTassements` now takes `ei_star` and returns four values. Some error paths also open Qt dialogs. The full suite currently fails.

To build a Windows executable from the current entry point, run these commands in the activated environment.

```powershell
python -m pip install pyinstaller
python -m PyInstaller --onefile --windowed main.py
```

The build targets `dist/main.exe`. The older `app.spec` references a previous entry point.

</details>
