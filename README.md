# TOPS

TOPS brings together three FPGA hardware security research projects that study how changes in supply voltage, temperature, and clock behavior affect side-channel leakage and fault susceptibility.

For more information, see [our workshop paper](./paper.pdf), accepted at the **OPTIMIST workshop**, co-located with **CHES 2026**.

## Repository structure

Each project has its own README with hardware requirements, setup instructions, and usage examples. Follow the project links below to get started.

| Project | Research focus | Contents |
| --- | --- | --- |
| [Chypnosis](./Chypnosis/) | How undervolting affects static side-channel leakage on FPGAs | ChipWhisperer-Lite sweep scripts and OpenTitan UART tools |
| [Chypothermia](./Chypothermia/) | How low temperatures slow or stop FPGA clocks and enable static side-channel analysis | Cryogenic measurement notebooks |
| [GlitchSnipe](./GlitchSnipe/) | How the frequency response of the power delivery network (PDN) affects where voltage faults occur on an FPGA | PDN profiling, time-to-digital converter (TDC) maps, and AES fault injection experiments |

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
