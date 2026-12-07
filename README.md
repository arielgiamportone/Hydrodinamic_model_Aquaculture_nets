<img src="assets/banner.webp" width="100%" alt="Hydrodynamic model for aquaculture nets — how current speed, net solidity, twine diameter and angle drive the load on a fish-farm net"/>

<p align="center">
  <img src="https://img.shields.io/badge/Learning_project-2024-22d3ee?style=for-the-badge&labelColor=0b1120" alt="Learning project, 2024"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22d3ee?style=for-the-badge&labelColor=0b1120" alt="MIT license"/></a>
  <img src="https://img.shields.io/badge/Python-scikit--learn-22d3ee?style=for-the-badge&logo=python&logoColor=white&labelColor=0b1120" alt="Python and scikit-learn"/>
  <img src="https://img.shields.io/badge/App-Streamlit-22d3ee?style=for-the-badge&logo=streamlit&logoColor=white&labelColor=0b1120" alt="Streamlit app"/>
</p>

<p align="center"><a href="#english"><b>English</b></a> · <a href="#español"><b>Español</b></a></p>

---

## English

Aquaculture cages live under the constant push of currents, and the load on the net depends on how fast the water moves, how much of the net is solid twine (its **solidity**), how thick the twine is and the angle at which the flow hits it. This 2024 learning project walks through a full data-science workflow on that problem (synthetic data, preprocessing, exploratory analysis, a regression model with grid search and an interactive dashboard) and pairs it with a small **Streamlit app** that shows the effect of each variable.

### At a glance

| | |
|---|---|
| **Question** | How do current speed, solidity, twine diameter and angle change the load on an aquaculture net? |
| **Variables** | Current 0.1–2.0 m/s · solidity 0.1–0.4 · twine 0.5–5 mm · angle 0–90° |
| **Notebook** | [`aqua_net_hydro.ipynb`](aqua_net_hydro.ipynb): synthetic data → preprocessing → EDA → linear regression → grid search → Dash dashboard |
| **App** | [`app_hydro.py`](app_hydro.py): Streamlit scatter plot of load against current speed, filtered by angle |
| **Data** | [`data.csv`](data.csv): 1,000 synthetic rows |

### The simplified load model in the app

The app computes the load with a simplified drag-type relation: **load ∝ v² · solidity · twine diameter · sin(angle)**. Load grows with the square of the current speed, linearly with solidity and twine diameter, and peaks when the flow hits the net square on (90°).

<img src="assets/load-model.webp" width="100%" alt="Charts of relative load against current speed for three solidities, and against angle of attack for three twine diameters"/>

### Read this before reusing it

- **The data are synthetic.** In the notebook the load column is drawn at random, independently of the other variables, so the regression there is a demonstration of the workflow, not a physical model. The app's formula is the part that reflects the physics.
- **Relative units.** The app's formula omits water density and the drag coefficient, so its values compare scenarios but are not newtons.
- **Natural next step:** replace the synthetic load with an established net-drag formulation, such as screen or Morison-type models, and validate against flume-tank or field data.

### Run it

```bash
pip install -r requirements.txt
streamlit run app_hydro.py
```

The notebook needs `faker`, `scikit-learn`, `seaborn` and `dash` as well.

### Related work

- [Trawl net model in Advanced Excel](https://github.com/arielgiamportone/Trawl_net_model_in_Advanced_Excel) and [trawl-design-lab](https://github.com/arielgiamportone/trawl-design-lab): net drag and sizing for trawls
- Portfolio: [arielgiamportone.github.io](https://arielgiamportone.github.io/en/)

---

## Español

Las jaulas de acuicultura soportan el empuje constante de las corrientes, y la carga sobre la red depende de la velocidad del agua, de cuánto de la red es hilo (su **solidez**), del grosor del hilo y del ángulo con el que llega el flujo. Este proyecto de aprendizaje de 2024 recorre un flujo completo de ciencia de datos sobre ese problema (datos sintéticos, preprocesamiento, análisis exploratorio, un modelo de regresión con búsqueda de hiperparámetros y un dashboard interactivo) y lo acompaña con una pequeña **app de Streamlit** que muestra el efecto de cada variable.

### En síntesis

| | |
|---|---|
| **Pregunta** | ¿Cómo cambian la velocidad de la corriente, la solidez, el diámetro del hilo y el ángulo la carga sobre una red de acuicultura? |
| **Variables** | Corriente 0,1–2,0 m/s · solidez 0,1–0,4 · hilo 0,5–5 mm · ángulo 0–90° |
| **Notebook** | [`aqua_net_hydro.ipynb`](aqua_net_hydro.ipynb): datos sintéticos → preprocesamiento → EDA → regresión lineal → grid search → dashboard en Dash |
| **App** | [`app_hydro.py`](app_hydro.py): gráfico de dispersión de la carga según la velocidad, filtrado por ángulo, en Streamlit |
| **Datos** | [`data.csv`](data.csv): 1.000 filas sintéticas |

### El modelo de carga simplificado de la app

La app calcula la carga con una relación simplificada de tipo arrastre: **carga ∝ v² · solidez · diámetro del hilo · sen(ángulo)**. La carga crece con el cuadrado de la velocidad, de forma lineal con la solidez y el diámetro del hilo, y es máxima cuando el flujo llega de frente a la red (90°). Las gráficas son las de la sección en inglés.

### Antes de reutilizarlo

- **Los datos son sintéticos.** En el notebook la columna de carga se genera al azar, sin relación con las demás variables, así que la regresión muestra el flujo de trabajo y no un modelo físico. La parte que refleja la física es la fórmula de la app.
- **Unidades relativas.** La fórmula de la app omite la densidad del agua y el coeficiente de arrastre: sirve para comparar escenarios, pero sus valores no son newtons.
- **Siguiente paso natural:** reemplazar la carga sintética por una formulación establecida de arrastre de redes, como los modelos de pantalla o de tipo Morison, y validarla con datos de canal de ensayo o de campo.

### Ejecutarlo

```bash
pip install -r requirements.txt
streamlit run app_hydro.py
```

El notebook necesita además `faker`, `scikit-learn`, `seaborn` y `dash`.

### Trabajos relacionados

- [Trawl net model in Advanced Excel](https://github.com/arielgiamportone/Trawl_net_model_in_Advanced_Excel) y [trawl-design-lab](https://github.com/arielgiamportone/trawl-design-lab): resistencia y dimensionamiento de redes de arrastre
- Portfolio: [arielgiamportone.github.io](https://arielgiamportone.github.io/)

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · <a href="https://orcid.org/0009-0000-1607-9743">ORCID</a></sub></p>
