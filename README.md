# Dispersive Flies Optimisation on mammograms (NetLogo)

Multi-agent systems project, M1 Computer and Network Systems, Université Paris-Saclay, 2026. A NetLogo model of Dispersive Flies Optimisation (DFO) in which tens of thousands of agents search a mammogram for bright regions that may correspond to microcalcifications. It reimplements the medical-imaging variant from al-Rifaie and Aber's paper and studies how its parameters change the swarm's behaviour.

This is a swarm-intelligence experiment. It is not a diagnostic tool.

## How the model works

- The mammogram is loaded into the patch grid (one patch per pixel, 500 × 667), and each patch caches its brightness.
- Each fly is a turtle. Its fitness is the brightness around its position.
- Flies sit on a ring. Each one moves toward the fitter of its two ring neighbours with a random step (Equation 9 of the paper), so information spreads slowly and several groups can settle on different bright areas instead of the whole swarm collapsing on one point.
- With probability `dt`, each coordinate of a fly is reset at random, independently of the other. This keeps the search exploring. Because x and y are reset separately, a thin cross of scattered flies can appear, as the paper describes.
- New positions are computed for every fly first, then applied at once, so updates are synchronous.

Two fitness modes:

- Mode I (radius 1) sums brightness over a 3 × 3 square and pinpoints single bright spots.
- Mode II (radius 10) takes the brightness on the outer edge of a 21 × 21 square minus the brightness of its centre, which pulls flies to the border of bright regions. The paper does not give the exact Mode II formula; this differential version is our choice.

![Final fly positions](docs/swarm_final_positions.png)

*Final fly positions from one run, with the mammogram hidden: most of the swarm gathers on one bright region, and the faint cross comes from the dimension-wise disturbance.*

## Parameters

| Slider | Role | Default |
| --- | --- | --- |
| `population-size` | number of flies (the paper uses 50,000) | 99,100 |
| `dt` | disturbance threshold, from 0.0001 to 0.01 | 0.001 |
| `max-iterations` | number of DFO cycles (the paper uses 25) | 20 |
| `algorithm-mode` | Mode I or Mode II | Mode I |

The interface also plots the best fitness and the swarm diversity over time.

## How to run

1. Install [NetLogo 7](https://www.netlogo.org/) or later.
2. Put a grayscale mammogram named `mammograph.png` (500 × 667 px) next to `dfo_mammography.nlogox`. No image is included in this repository. Public datasets such as [mini-MIAS](http://peipa.essex.ac.uk/info/mias.html) can be used.
3. Open the model, press SETUP, then GO.

With around 100,000 flies, fitness evaluation is slow in NetLogo. Lower `population-size` for quicker runs.

## Reference

M. M. al-Rifaie and A. Aber, "Dispersive Flies Optimisation and Medical Imaging," in *Recent Advances in Computational Optimization*, Springer, 2016.

Stack: NetLogo.
