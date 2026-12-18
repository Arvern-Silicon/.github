<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="https://raw.githubusercontent.com/Arvern-Silicon/arvern/main/doc/img/aRVern_dark_title.png">
    <img src="https://raw.githubusercontent.com/Arvern-Silicon/arvern/main/doc/img/aRVern_light_title.png"
         alt="aRVern" width="460">
  </picture>
</p>

<p align="center">
  <strong>Production-grade RISC-V. Plain Verilog. Zero bloat.</strong><br>
  An open-source RISC-V processor core and a complete SoC ecosystem engineered with decades of commercial silicon experience.
</p>

<p align="center">
  <a href="https://arvern-silicon.com"><strong>arvern-silicon.com</strong></a> ·
  <a href="https://arvern-silicon.com/docs/soc/tang_start/">Get started</a> ·
  <a href="https://github.com/Arvern-Silicon/arvern/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://arvern-silicon.com/demos/">
    <img src="https://raw.githubusercontent.com/Arvern-Silicon/.github/main/profile/aRVern_showreel.gif"
         alt="An aRVern SoC on a Sipeed Tang Console 138K running Freedoom, Commander Keen 4, Wolfenstein 3D, graphics demos and LVGL over HDMI"
         width="640">
  </a>
</p>

---

## What is aRVern?

**aRVern** is a highly configurable RV32 RISC-V core and an independent IP ecosystem built for IoT and microcontroller-class applications. Written entirely in clean, portable **Verilog-2001** and built on a standard **AHB-Lite** fabric, it delivers commercial-grade quality under a permissive **BSD 3-Clause** license.

No proprietary generators, no high-level synthesis wrappers, and no vendor lock-in. Just rock-solid RTL designed by industry veterans who know what it takes to bring a design to mass production.

The ecosystem is partitioned into five modular repositories:

## Repositories

| Repository | Focus | Description |
|------------|-------|-------------|
| 🧠 **[arvern](https://github.com/Arvern-Silicon/arvern)** | **CPU Core** | A single-issue, in-order, 4-stage **RV32I[E]MBC** RISC-V processor. Features optional M/B/C extensions, S+U privilege modes, PMP with Smepmp, Smrnmi resumable NMI, double-trap handling, hardware counters, **RISC-V Debug 1.0** external debug with Sdtrig triggers, and dual AHB-Lite manager interfaces. Highly parameterized to let designers dial in their perfect sweet spot between silicon area, frequency, and IPC. |
| 🧩 **[arvern-ips](https://github.com/Arvern-Silicon/arvern-ips)** | **IP Library** | Reusable AHB-Lite building blocks: a multi-manager interconnect fabric, ROM/SRAM controllers, ACLINT timer, PLIC interrupt controller, an AHB-to-APB bridge with **GPIO, I2C, UART, I2S audio, SPI and a USB host** for HID devices, an **SDR SDRAM controller** with **instruction and data caches** for the core, peripheral templates, a custom-CSR peripheral, and the debug transport modules (**JTAG, cJTAG, UART and I2C**) that connect a host to the core's Debug Module. |
| 🖥️ **[arvern-belenos](https://github.com/Arvern-Silicon/arvern-belenos)** | **Graphics** | Belenos, a frame-buffer graphic controller with an optional 2D GPU: fills, copies, blending, textured and affine blits, lines and a hardware cursor, with built-in MIPI-DBI, MIPI-DPI and HDMI drivers, a C driver and an LVGL v9 driver. Five personas scale it from a display controller to a GPU for games. Stable since 1.0.0: registers, commands and driver interface frozen. |
| 🔌 **[arvern-soc](https://github.com/Arvern-Silicon/arvern-soc)** | **Reference SoCs** | End-to-end integration examples: an ASIC chip example for synthesis and implementation trials, a working FPGA system for the Terasic **DE0-Nano-SoC** with an LCD, and a small game console on the Sipeed **Tang Console 138K** that runs **Doom (Freedoom)** from 32 MB of SDRAM behind caches (LCD or HDMI, USB, audio, microSD, games and LVGL), each with firmware, external debug and prebuilt bitstreams. |
| 🛠️ **[arvern-tools](https://github.com/Arvern-Silicon/arvern-tools)** | **Host Tools** | Python host-side debug tools for Windows, Linux and macOS: a firmware loader, a command-line debugger, a GDB server for GDB, CLion or VS Code, and a GUI. They drive the UART, I2C and JTAG debug links over ordinary USB adapters; cJTAG targets are debugged with a J-Link. |

## Where to start

- **New here?** Start at [**arvern-silicon.com**](https://arvern-silicon.com): demos, a first-30-minutes guide for the Tang Console 138K, and the full documentation.
- **Exploring the architecture?** Read the [**arvern**](https://github.com/Arvern-Silicon/arvern) core README for the ISA specs, CSR inventory, and performance configuration options.
- **Building a custom system?** Grab the modular building blocks you need from [**arvern-ips**](https://github.com/Arvern-Silicon/arvern-ips).
- **Need a display?** [**arvern-belenos**](https://github.com/Arvern-Silicon/arvern-belenos) drives LCDs and HDMI, with a GPU, a C driver and LVGL.
- **Want to see it run?** Check out [**arvern-soc**](https://github.com/Arvern-Silicon/arvern-soc) for the DE0-Nano-SoC and Tang Console 138K FPGA systems and the ASIC synthesis example.
- **Debugging firmware?** Connect to the core with OpenOCD or a J-Link (including cJTAG), or with [**arvern-tools**](https://github.com/Arvern-Silicon/arvern-tools) over UART, I2C or JTAG.

## Verification

- **100 % line, branch and toggle code coverage** of the core and of every IP with its own simulation flow (the shared primitives are exercised through the IPs that use them), with every exclusion argued in the repositories.
- Passes the official **RISC-V Architectural Certification Tests (ACT4)** on all four reference personas of the core: **620 tests, no waivers** ([result](https://arvern-silicon.com/docs/core/spec_compliance_notes/#architectural-certification-result-riscv-arch-test)).
- **About 440 directed tests**, each run across up to **36 timing variants** (random wait states, stalls, interrupt injection), with the whole suite's base variant on **59 RTL configurations**.
- **Clean Verilator and VC Static signoff lint** on all 59 configurations.

Every number above is in the repositories, with the method behind it: [verification overview](https://arvern-silicon.com/verification/).

## Latest releases

Core 1.1.0, IPs 1.2.0, Belenos 1.0.0, SoC examples 2.0.0 and tools 1.1.0. What changed, and how to upgrade: the release notes of the [core](https://github.com/Arvern-Silicon/arvern/blob/main/CHANGELOG.md), [IPs](https://github.com/Arvern-Silicon/arvern-ips/blob/main/CHANGELOG.md), [SoC examples](https://github.com/Arvern-Silicon/arvern-soc/blob/main/CHANGELOG.md), [graphics](https://github.com/Arvern-Silicon/arvern-belenos/blob/main/CHANGELOG.md) and [tools](https://github.com/Arvern-Silicon/arvern-tools/blob/main/CHANGELOG.md).

## License

All repositories in the Arvern Silicon ecosystem are licensed under the **BSD 3-Clause** license. A few game ports in arvern-soc (Freedoom's engine, Flashback, Commander Keen 4, Wolfenstein 3D, Prince of Persia) are under the GNU GPL, as their READMEs state.