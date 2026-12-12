# PFV_BDD_SCA

Polynomial Formal Verification of Parallel Prefix Adders (Kogge-Stone, Brent-Kung, Sklansky) using BDD-V, SCA-V and BSCV (BDD-SCA Co-Verification).

## Key results

| | |
|---|---|
| SCA stage size (BSCV) | exactly 5n - 1 terms, any topology |
| SCA-V | aborts at 32 bits |
| BSCV | verifies all cases up to 64 bits |
| BDD nodes, BSCV vs BDD-V | 2.4x to 2.6x fewer |
| Faults decided (417, 16-bit) | BDD-V 100%, BSCV 90%, SCA-V 44% |

## Figures

### Three-stage partition
![Partition of parallel prefix adder on three stages](IMAGES/FIG%2001.png)

### Prefix carry networks (n = 16)
![KSA, BKA and SA carry networks](IMAGES/FIG%2002.png)

### BSCV architecture
![BSCV architecture](IMAGES/FIG%2003.png)

### Scalability
![SCA peak terms, BDD peak nodes, BSCV peak nodes](IMAGES/FIG%2004.png)

### Polynomial size during backward rewriting (BKA-16)
![Polynomial size during backward rewriting of the 16-bit BKA](IMAGES/FIG%2005.png)

### Single-gate faults decided
![Share of single-gate faults decided by each verifier](IMAGES/FIG%2006.png)
