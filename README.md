# RDT-entropy

Shell-based entropy measure for the Recursive Division Tree: a structural approach to analyzing integer complexity through depth distributions.

## Overview

This repository contains the implementation and experimental code for shell-based RDT entropy, a novel information-theoretic measure that characterizes how integers distribute across recursive depth layers. Unlike classical Shannon entropy which treats all outcomes equally, shell entropy accounts for the hierarchical complexity structure induced by RDT depth.

## Key Features

- **Python implementation** of RDT depth computation with O(log n) complexity
- **Shell entropy calculator** for arbitrary probability distributions
- **Experimental toolkit** for analyzing uniform, biased, prime, and composite distributions
- **Visualization tools** for shell probability distributions
- **Scaling analysis** up to N=100,000

## Main Results

- Shell entropy distinguishes primes (H≈1.21 bits) from composites (H≈1.06 bits) at N=5000
- Most integers concentrate in 2-3 adjacent depth shells (effective shell count ≈2)
- Small-biased distributions show higher entropy (H≈1.53 bits) due to shallow shell spread
- Stable behavior across scaling and parameter variations

## Quick Start
```python
from rdt_entropy import compute_rdt_depths, shell_entropy

# Compute RDT depths for integers 1 to N
N = 5000
alpha = 1.5
depths = compute_rdt_depths(N, alpha)

# Define probability distribution (e.g., uniform)
p = {n: 1/N for n in range(1, N+1)}

# Calculate shell entropy
H_shell, shell_probs, H_bits = shell_entropy(p, depths)
print(f"Shell entropy: {H_bits:.3f} bits")
```

## Installation
```bash
git clone https://github.com/rrg314/RDT-entropy
cd RDT-entropy
pip install -r requirements.txt
```

### Requirements
- Python 3.8+
- NumPy
- Matplotlib
- (optional) Jupyter for notebooks

## Key Algorithms

### RDT Depth Computation
Given integer n ≥ 2 and parameter α > 0:
1. Start with x = n
2. While x > 1:
   - d = max(2, ⌊(log x)^α⌋)
   - x = ⌊x / d⌋
   - depth += 1
3. Return depth

### Shell Entropy
Given probability distribution p(n) and depths R(n):
1. Compute shell probabilities: P_d = Σ p(n) for all n with R(n) = d
2. Calculate entropy: H = -Σ P_d log₂(P_d)

## Reproducibility

All experiments from the paper are fully reproducible using the provided Jupyter notebooks and Python scripts.

## Applications

- **Cryptographic analysis**: Key space structure analysis
- **Data compression**: Exploiting depth-based redundancy
- **Number theory**: Prime distribution characterization
- **Complexity theory**: Integer complexity measures

## Citation

If you use this code in your research, please cite:
```bibtex
@misc{reid2025shell,
  author = {Reid, Steven},
  title = {Structural Entropy Analysis of Integer Depth via Recursive Division Tree},
  year = {2025},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.17682287},
  url = {https://doi.org/10.5281/zenodo.17682287}
}
```

Also cite the foundational RDT work:
```bibtex
@misc{reid2025rdt,
  author = {Reid, Steven},
  title = {Recursive Division Tree: A Log-Log Algorithm for Integer Depth},
  year = {2025},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.17487650},
  url = {https://doi.org/10.5281/zenodo.17487650}
}
```

## License

This work is licensed under CC BY 4.0. See LICENSE for details.

## Author

**Steven Reid**  
Independent Researcher  
ORCID: [0009-0003-9132-3410](https://orcid.org/0009-0003-9132-3410)

## Acknowledgments

All ideas and theoretical developments are original work of the author. AI tools (Claude, Anthropic, GPT) assisted with script development and minor manuscript editing.

## Related Work

- [Recursive Division Tree: A Log-Log Algorithm for Integer Depth](https://doi.org/10.5281/zenodo.17487650)
- Shannon, C.E. (1948). A mathematical theory of communication
- Cover & Thomas (2006). Elements of Information Theory

## Contributing

Contributions welcome! Please open an issue or submit a pull request.

💻 Code: https://github.com/rrg314/RDT-entropy

#Mathematics #InformationTheory #Research #NumberTheory
