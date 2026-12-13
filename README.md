# TOPS

TOPS brings together three FPGA hardware security research projects that study how changes in supply voltage, temperature, and clock behavior affect side-channel leakage and fault susceptibility.

For more information, see [our workshop paper](./Paper.pdf), accepted at the **OPTIMIST workshop**, co-located with **CHES 2026**.

## Repository Structure

TOPS consists of three independent research projects. Each project
includes a dedicated README describing its implementation, hardware
requirements, experimental setup, and usage instructions.

| Project | Research Focus | Repository Contents |
|---|---|---|
| [Chypnosis](./Chypnosis/) | Undervolting-based static side-channel analysis | Voltage and frequency sweep notebooks, SRAM data-retention analysis, impedance analysis, visualization scripts, and OpenTitan AES UART control scripts |
| [Chypothermia](./Chypothermia/) | Cryogenic clock freezing for static side-channel analysis | RTL designs, Vivado IP, Libero components, FPGA constraints, UART interfaces, and measurement notebooks for AMD and Microchip FPGAs |
| [GlitchSnipe](./GlitchSnipe/) | Frequency-dependent localized voltage fault injection | PDN characterization, distributed TDC profiling, FPGA designs and constraints, spatial sensitivity analysis, and AES-128 differential fault analysis notebooks |

## Citation

If you use TOPS in your research, please cite the following three papers. You can copy the BibTeX entries below into your bibliography.

### [GlitchSnipe](https://doi.org/10.46586/tches.v2026.i4.863-889)

```bibtex
@article{dana2026glitchsnipe,
  author  = {Khojasteh Dana, Fatemeh and Khalaj Monfared, Saleh and
             Okhravi, Hamed and Tajik, Shahin},
  title   = {{GlitchSnipe}: Toward Localized Voltage Fault Attacks},
  journal = {IACR Transactions on Cryptographic Hardware and Embedded Systems},
  year    = {2026},
  volume  = {2026},
  number  = {4},
  pages   = {863--889},
  doi     = {10.46586/tches.v2026.i4.863-889}
}
```

### [Chypothermia](https://arxiv.org/abs/2609.11442)

```bibtex
@inproceedings{dana2027chypothermia,
  author    = {Khojasteh Dana, Fatemeh and Cetin, Mehmet Ali and
               Wang, Xinrui and Butler, Andrew and Yarom, Yuval and Tajik, Shahin},
  title     = {{Chypothermia}: Clock Freezing for Static Side-channel Attacks},
  booktitle = {2027 IEEE Symposium on Security and Privacy (SP)},
  year      = {2027},
  note      = {Accepted for publication},
  url       = {https://arxiv.org/abs/2609.11442}
}
```

### [Chypnosis](https://doi.org/10.1109/SP63933.2026.00090)

```bibtex
@inproceedings{mitard2026chypnosis,
  author    = {Mitard, Kyle and Khalaj Monfared, Saleh and
               Khojasteh Dana, Fatemeh and Dumitru, Robert and
               Yarom, Yuval and Tajik, Shahin},
  title     = {{Chypnosis}: Undervolting-based Static Side-channel Attacks},
  booktitle = {2026 IEEE Symposium on Security and Privacy (SP)},
  year      = {2026},
  doi       = {10.1109/SP63933.2026.00090}
}
```

## Responsible use

TOPS is intended for academic research and authorized hardware security evaluation. Perform experiments only on hardware you own or have explicit permission to test.
