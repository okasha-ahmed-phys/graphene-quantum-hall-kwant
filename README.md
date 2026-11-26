# Integer Quantum Hall Effect in Monolayer Graphene

A numerical simulation of the half-integer quantum Hall effect in a disordered six-terminal graphene Hall bar, using a tight-binding model and the Landauer–Büttiker formalism in [Kwant](https://kwant-project.org).

Research project at the School of Natural Sciences, NUST (2026), supervised by **Dr. Ali Paracha**.

![Hall and longitudinal conductivity](report/figures/conductivity.png)

## What it shows

- **Dirac-point step:** the Hall conductivity jumps directly from $-2\,e^2/h$ to $+2\,e^2/h$ at $E_F = 0$, with no zero plateau. This is the signature of massless Dirac fermions.
- **Plateau sequence:** the plateaus follow $\sigma_{xy} = \pm 4\,(n + \tfrac12)\,e^2/h$, i.e. $\pm2, \pm6, \ldots$
- **Edge transport:** $\sigma_{xx}$ vanishes on the plateaus and peaks only at transitions between Landau levels.

The full write-up is in [`report/graphene_qhe_report.pdf`](report/graphene_qhe_report.pdf).

## Model

| Ingredient | Implementation |
|---|---|
| Lattice | Honeycomb, nearest-neighbour hopping $t$ |
| Magnetic field | Peierls phase in the Landau gauge, flux $\phi = 0.015$ per unit area |
| Disorder | Uniform on-site (Anderson) disorder, $W_\text{dis} = 0.2\,t$, averaged over 40 realisations |
| Geometry | $40 \times 24$ Hall bar with source, drain and four voltage probes |
| Transport | Multi-terminal Landauer–Büttiker; $\sigma_{xx}, \sigma_{xy}$ from inverting $R_{xx}, R_{xy}$ |

## How to run

Open `graphene_qhe.ipynb` in Google Colab and run all cells. The first two cells install Kwant through conda. Locally:

```bash
conda install -c conda-forge kwant numpy scipy matplotlib
jupyter notebook graphene_qhe.ipynb
```

The full sweep (71 energies × 40 disorder realisations) takes several minutes. To change the physics, edit `phi_val`, `W_dis` and `num_realizations` in the simulation cell.

## References

- K. S. Novoselov *et al.*, Nature 438, 197 (2005); Y. Zhang *et al.*, Nature 438, 201 (2005).
- M. Büttiker, Phys. Rev. Lett. 57, 1761 (1986).
- C. W. Groth, M. Wimmer, A. R. Akhmerov, X. Waintal, *Kwant: a software package for quantum transport*, New J. Phys. 16, 063065 (2014).
