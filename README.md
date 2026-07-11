# Road-Safety Braking Model

A physics-based simulation project that studies how **road adhesion, vehicle speed, and human reaction time** influence stopping distance and rear-end collision severity.

The objective is not to reproduce every detail of tyre-road interaction. Instead, the project builds an interpretable model that can answer a practical engineering question:

> Under which conditions does improving road-surface adhesion meaningfully reduce collision risk, and when is reducing speed or reaction delay more important?

## Project scope

The analysis compares two representative environments:

- **High-speed road / motorway scenario**
- **Urban road scenario**

For each case, the model explores how changes in the coefficient of friction affect:

- braking distance;
- total stopping distance;
- remaining impact speed when the available distance is insufficient;
- the relative contribution of reaction time and road-surface quality.

## Physical model

The stopping process is separated into two stages.

### 1. Reaction phase

Before braking begins, the vehicle continues travelling approximately at its initial speed:

```text
reaction distance = initial speed × reaction time
```

This term represents the human component of the problem and creates a distance that better tyres or a higher-friction surface cannot recover.

### 2. Braking phase

Once braking begins, the simplified model relates deceleration to the tyre-road friction coefficient and gravity. This makes it possible to study how adhesion changes the distance required to stop and the impact speed when the available distance is limited.

The model explicitly converts speeds from **km/h to m/s** before performing the calculations to maintain dimensional consistency.

## Analysis workflow

1. Define road speed, reaction time, available distance, and friction range.
2. Calculate reaction distance.
3. Estimate braking behaviour for each adhesion scenario.
4. Determine whether the vehicle stops before the obstacle.
5. Calculate residual impact speed when a collision still occurs.
6. Compare motorway and urban scenarios.
7. Interpret the engineering implications for infrastructure investment and road-safety policy.

## Main insights

- **Reaction time creates a hard safety constraint.** A meaningful part of the available distance can be consumed before braking starts.
- **Road adhesion becomes more valuable at high speed.** Because braking energy grows strongly with velocity, changes in friction have a larger effect in high-speed scenarios.
- **Speed reduction is especially effective in urban environments.** Lower operating speeds reduce both stopping distance and impact severity.
- **Infrastructure and human factors should not be analysed separately.** High-friction surfaces can improve safety, but they do not remove the risk created by delayed reactions or excessive speed.

## Engineering value

This project is more than a stopping-distance calculator. It demonstrates:

- translation of a real safety problem into a mathematical model;
- dimensional analysis and correction of unit inconsistencies;
- sensitivity analysis;
- comparison of alternative operating scenarios;
- interpretation of technical results for infrastructure decisions;
- explicit discussion of model assumptions and limitations.

## Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## How to run

```bash
git clone https://github.com/javiergonzalvez07-star/modelado-friccion-seguridad-vial.git
cd modelado-friccion-seguridad-vial

python -m venv .venv
```

Activate the environment and install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install numpy matplotlib jupyter
```

Open the notebook and run the cells in order.

## Limitations

The model is intentionally simplified. It does not fully represent:

- tyre temperature and wear;
- anti-lock braking control;
- aerodynamic drag;
- road gradient;
- vehicle load transfer;
- wet-surface dynamics;
- driver-to-driver variability;
- detailed crash mechanics.

The results should therefore be interpreted as a **comparative engineering study**, not as a certified vehicle-safety calculation.

## Next steps

- Introduce uncertainty distributions for reaction time and friction.
- Run Monte Carlo simulations to estimate collision probability.
- Add wet and dry road scenarios.
- Compare different vehicle masses and braking systems.
- Validate the simplified model against published stopping-distance data.

## Author

**Javier Gonzálvez Sempere**  
Double Degree student in Mathematical Engineering and Physics.

- Portfolio: https://javiergonzalvez07-star.github.io/
- GitHub: https://github.com/javiergonzalvez07-star
