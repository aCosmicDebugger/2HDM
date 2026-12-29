# Cosmological bounds on a possible electron-to-proton mass ratio variation and constraints in the lepton-specific 2HDM

[![DOI](https://zenodo.org/badge/DOI/10.1016/j.astropartphys.2025.103090.svg)](https://doi.org/10.1016/j.astropartphys.2025.103090)
[![arXiv](https://img.shields.io/badge/arXiv-2407.08921-b31b1b)](https://arxiv.org/abs/2407.08921)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--7182--7273-green)](https://orcid.org/0000-0001-7182-7273)

**Publication:** R. G. Albuquerque, R. F. L. Holanda, I. E. T. R. Mendonça and P. S. Rodrigues da Silva, *Astroparticle Physics* **168**, 103090 (2025). [Published article](https://doi.org/10.1016/j.astropartphys.2025.103090).

## Research question and methodology

Can astrophysical observations constrain a redshift-dependent electron-to-proton mass ratio, $\mu=m_e/m_p$, and thereby restrict parameters of a lepton-specific two-Higgs-doublet model (LS2HDM)?

- Combine galaxy-cluster gas mass fraction measurements and Type Ia supernova luminosity distances.
- Reconstruct luminosity distances using Gaussian process regression and compare observed and theoretical cluster gas mass fractions to infer constraints on $\mu$.
- Relate the cosmological constraints to the ratio of Higgs vacuum expectation values, $\tan\beta=v_2/v_1$, in the LS2HDM.
- Examine the allowed scalar-mass parameter space in conjunction with the muon anomalous magnetic moment used in the paper.

## Published findings

- The inferred mass ratio is consistent with no redshift variation at the one-sigma level.
- The study reports $\cot\beta=(2.003\pm0.081)\times10^{-3}$ and $v_2=240.57\pm2.93\,\mathrm{GeV}$ under its model assumptions.
- Combining the cosmological analysis with the muon magnetic-moment discrepancy considered in the study further restricts the allowed LS2HDM scalar masses. These bounds are model-dependent and should be interpreted using the assumptions of the published analysis.

See the [paper](https://doi.org/10.1016/j.astropartphys.2025.103090) and [preprint](https://arxiv.org/abs/2407.08921) for the full methodology, uncertainty estimates and limitations.

## Repository contents

- [Main analysis notebook](2407.08921%20-%20Observational%20bounds%20on%20a%20possible%20electron-to-proton%20mass%20ratio%20variation%20and%20constraints%20in%20the%20%20L2HDM.ipynb)
- [Gaussian process reconstruction notebook](GPR%20das%20dist%C3%A2ncias%20de%20luminosidade.ipynb)
- CSV datasets, plots and Python dependencies (`requirements.txt`).

## Reproduce the analysis

### **1. Clone the Repository** 

To get started, clone this repository to your local machine: 
```bash 
git clone https://github.com/aCosmicDebugger/2HDM.git
```

and open the repo directory:
```bash
cd 2HDM
```


---
### **2. Create a Python Virtual Environment**

Create a virtual environment to isolate the dependencies of this project:
```bash
python -m venv .myenv
```
Activate the environment:
 - On Linux / macOS:

```bash
source .myenv/bin/activate
```

- On Windows
```bash
.myenv\Scripts\activate
```




---
### **3. Install Dependencies**

With the virtual environment activated, install the required packages using the `requirements.txt` file:

```bash
pip install -r requirements.txt
```

---
### **4. Run the Notebook**

Start the Jupyter Notebook server:
```bash
jupyter notebook
```
