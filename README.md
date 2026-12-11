# Caravel user project (OpenLane exercise, 2022)

This repository is a copy of the efabless [Caravel user project template](https://github.com/efabless/caravel_user_project), created in October 2022 as a starting point for the OpenLane RTL-to-GDS flow on the open-source Caravel SoC harness.

It contains the template's example design, a 32-bit counter with a Wishbone interface (`verilog/rtl/user_proj_example.v`), the user-project wrapper, and the OpenLane configuration and hardened views (GDS, LEF, DEF) that come with it. The design is the template's, not mine.

For my own RTL-to-results work, see:

- [stochastic-sobel-edge-detection](https://github.com/omar1405/stochastic-sobel-edge-detection): binary versus stochastic-computing edge detection, with ASIC (SAED32, ASAP7) and FPGA results.
- [parallel-lfsr](https://github.com/omar1405/parallel-lfsr): a parameterized multi-word LFSR with PPA results.

The template's own documentation is in [`docs/source`](docs/source/index.rst). The template is licensed under Apache 2.0; see [LICENSE](LICENSE).

---

Omar Elsayed · [omarelsayed1.com](https://omarelsayed1.com)
