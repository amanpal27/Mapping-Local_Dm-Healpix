# Mapping Local Volume Dispersion Measure (DM) with HEALPix

This repository contains the dataset processing, physical modeling, and sky pixelization algorithms for mapping the dispersion measure (DM) contributions of galaxy halos in the nearby universe ($D \le 80 \text{ Mpc}$). 

Using the HECATE Nearby Galaxy Catalog, the framework computes the stellar-to-halo mass relation, calculates individual galactic virial radii, applies a parametric Toy Halo DM density profile, and projects these contributions onto a spherical full-sky map using HEALPix pixelation. This is essential for studying extra-galactic dispersion contributions in Fast Radio Burst (FRB) propagation models.

---

## Table of Contents
1. [Core Scientific Pipeline](#core-scientific-pipeline)
2. [Astrophysical Equations & Modeling](#astrophysical-equations--modeling)
   - [Stellar-to-Halo Mass Relation](#stellar-to-halo-mass-relation)
   - [Virial Radius Calculation](#virial-radius-calculation)
   - [Toy Halo Dispersion Measure Profile](#toy-halo-dispersion-measure-profile)
3. [HEALPix Mapping & Disk Query Algorithm](#healpix-mapping--disk-query-algorithm)
4. [Repository Structure](#repository-structure)
5. [Installation & Usage](#installation--usage)

---

## Core Scientific Pipeline

1. **HECATE Catalog Cleaning**: Loads HECATE nearby galaxies, filtering out missing values and restricting coordinates to $D \le 80 \text{ Mpc}$.
2. **Halo Property Estimation**: Maps stellar mass proxies to halo masses and calculates corresponding physical virial boundaries.
3. **DM Profile Implementation**: Computes the dispersion contribution along the line of sight as a function of the impact parameter ($b$).
4. **Spherical Pixel Projection**: Performs disc queries on the HEALPix sphere to identify pixels overlapping each galaxy's virial angular cone, assigning and accumulating DM contributions.
5. **Full-Sky Visualisation**: Generates mollweide projections of the accumulated dispersion measure mapping the local cosmic web.

---

## Astrophysical Equations & Modeling

### Stellar-to-Halo Mass Relation
The total halo mass ($M_{\text{halo}}$) is estimated from the galaxy's stellar mass ($M_*$) using an empirical offset ($\Delta = 1.7$):
$$\log_{10} M_{\text{halo}} = \log_{10} M_* + \Delta$$

### Virial Radius Calculation
The virial radius ($R_{\text{vir}}$) in kpc defines the spatial boundary of the galaxy's halo:
$$R_{\text{vir}} = 250 \times 10^{\frac{\log_{10} M_{\text{halo}} - 12}{3}} \text{ kpc}$$

### Toy Halo Dispersion Measure Profile
The dispersion measure ($DM_{\text{halo}}$ in $\text{pc cm}^{-3}$) at an impact parameter $b$ (representing the perpendicular distance from the line of sight to the galaxy center) is modeled as:
$$DM_{\text{halo}}(b) = DM_0(M_{\text{halo}}) \left( 1 + \frac{b}{r_s} \right)^{-\alpha} \sqrt{ 1 - \left(\frac{b}{R_{\text{vir}}}\right)^2 } \quad \text{for } b \le R_{\text{vir}}$$
$$DM_{\text{halo}}(b) = 0 \quad \text{for } b > R_{\text{vir}}$$

Where:
* $r_s = 0.3 \, R_{\text{vir}}$ is the scale radius.
* $\alpha = 1.5$ is the profile slope.
* $DM_0(M_{\text{halo}}) = k \cdot M_{\text{halo}}^{1/3}$ is the central dispersion measure (scaled by $k = 0.035$).

---

## HEALPix Mapping & Disk Query Algorithm

1. **Vector Projection**: Translates angular coordinates (RA, Dec) to 3D unit vectors on the celestial sphere using `healpy.ang2vec`.
2. **Disc Query**: For each galaxy, the angular virial radius is calculated as $\theta_{\text{vir}} = R_{\text{vir}} / D$. The function `healpy.query_disc` returns all pixel indexes inside this angular cone for a given resolution parameter `nside`.
3. **Impact and Integration**: For each overlapped pixel:
   - The angular separation $\theta$ from the galaxy center is calculated.
   - The impact parameter is found via $b = D \cdot \theta$.
   - The line-of-sight path length is $L(b) = 2\sqrt{R_{\text{vir}}^2 - b^2}$.
   - The dispersion measure contribution $DM_{\text{halo}}(b)$ is added to the pixel.
4. **Full-Sky Accumulation**: Summing up values from all catalog sources maps the localized cosmic structure's contribution to the dispersion measure of cosmological signals.

---

## Repository Structure

```
Mapping-Local_Dm-Healpix/
├── .gitignore             # Git ignore configuration
├── README.md              # Project documentation (this file)
├── requirements.txt       # Python dependencies
├── data/                  # Data directory
│   └── README.md          # HECATE catalog instructions
├── notebooks/             # Main analysis notebooks
│   └── mapping_local_volume_dm_with_healpix.ipynb
└── reports/               # Research reports and presentations
    └── Capstone_Project_Report.pdf
```

---

## Installation & Usage

1. **Clone the repository**:
   ```bash
   git clone https://github.com/amanpal27/Mapping-Local_Dm-Healpix.git
   cd Mapping-Local_Dm-Healpix
   ```

2. **Set up virtual environment & install requirements**:
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate

   pip install -r requirements.txt
   ```

3. **Running the Analysis**:
   Open and execute the cells inside the Jupyter notebook:
   ```bash
   jupyter notebook notebooks/mapping_local_volume_dm_with_healpix.ipynb
   ```
