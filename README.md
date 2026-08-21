![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Crypto-Agile NTT Butterfly Unit — Single Tile

**Tiny Tapeout submission, SkyWater 130nm, TTSKY26C shuttle**

- [Read the full project documentation](docs/info.md)

## What is this?

This project implements a Number Theoretic Transform (NTT) butterfly unit that is
*crypto-agile*: a single hardware datapath performs modular butterfly arithmetic for
all three NIST post-quantum cryptography standards, selected at runtime rather than at
synthesis time — and fits within one Tiny Tapeout tile.

The three supported parameter sets are ML-KEM (FIPS 203, q = 3329), ML-DSA
(FIPS 204, q = 8380417), and FN-DSA / Falcon (FIPS 206, q = 12289). The design uses a
radix-2 bit-serial Montgomery multiplier, which is valid for any odd modulus, so
switching schemes costs only a mux on the modulus constant and a change in the serial
counter's terminal value — no per-scheme reduction hardware.

Area is the binding constraint at 1×1, so the arithmetic is aggressively time-shared:
a single 25-bit three-operand adder serves the partial-product accumulation, the
Montgomery correction, and the butterfly add/subtract, sequenced across cycles by the
control FSM. Flip-flop count, not combinational logic, sets the floor on this tile.

**Research contribution:** a survey of every historical Tiny Tapeout shuttle found no
prior PQC or NTT submission. This design shows that runtime crypto-agility across all
three NIST standards is achievable inside a single tile, and quantifies the
latency-for-area trade made by full datapath sharing. To be precise about scope: the
design performs butterfly *arithmetic*, not encryption or key encapsulation — it is the
inner-loop kernel that a full ML-KEM/ML-DSA/FN-DSA implementation would call.

## Design summary

- **Top module:** `tt_um_pqc_ntt_bfly`
- **Tile size:** 1×1
- **Real device count:** 822 logic cells(SkyWater 130nm sky130_fd_sc_hd)
- **Clock:** 35 ns period (~28.5 MHz)
- **Verified:** DRC, LVS, Antenna, and lint checks clean; zero timing violations across all nine PVT corners
- **Verification:** cocotb regression checked against an exhaustive Python golden model covering all three schemes

## What is Tiny Tapeout?

Tiny Tapeout is an educational project that aims to make it easier and cheaper than
ever to get your digital and analog designs manufactured on a real chip.

To learn more, visit https://tinytapeout.com.

## Resources

- [FAQ](https://tinytapeout.com/faq/)
- [Digital design lessons](https://tinytapeout.com/digital_design/)
- [Build your design locally](https://www.tinytapeout.com/guides/local-hardening/)

## Credits

This work was carried out at the Center of Excellence in Integrated Circuits and
Systems (ICAS), Department of Electronics and Communication Engineering, RV College
of Engineering, Bengaluru.
