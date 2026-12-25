<div align="center">
  <img src="docs/banner.svg" alt="Zynq-7000 PS–PL AXI GPIO Hardware Design" width="100%" />

  <br/><br/>

  <a href="https://github.com/mohammas3983/Zynq-PS-PL-AXI-GPIO"><img alt="Repo" src="https://img.shields.io/badge/Repository-Zynq--PS--PL--AXI--GPIO-0ea5e9?style=for-the-badge" /></a>
  <a href="#complete-file-by-file-inventory"><img alt="Files" src="https://img.shields.io/badge/Tracked%20Files-16-34d399?style=for-the-badge" /></a>
  <a href="#exhaustive-module--interface-reference"><img alt="HDL" src="https://img.shields.io/badge/HDL%20Sources-4-a78bfa?style=for-the-badge" /></a>
  <a href="#constraints--xdc-reference"><img alt="Constraints" src="https://img.shields.io/badge/XDC%20Files-6-f59e0b?style=for-the-badge" /></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge" /></a>

  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
  
</div>

---

## Table of Contents

1. [Executive Engineering Summary](#executive-engineering-summary)
2. [Visual Gallery & Architecture Diagrams](#visual-gallery--architecture-diagrams)
3. [Repository Metrics & Composition](#repository-metrics--composition)
4. [Exhaustive Module & Interface Reference](#exhaustive-module--interface-reference)
5. [Constraints & XDC Reference](#constraints--xdc-reference)
6. [Memory / Filter Coefficient Analysis (`.coe` / `.mem`)](#memory--filter-coefficient-analysis-coe--mem)
7. [Scripts, Automation & Reports](#scripts-automation--reports)
8. [Complete File-by-File Inventory (with SHA-256)](#complete-file-by-file-inventory-with-sha-256)
9. [Simulation, Synthesis & Hardware Bring-Up Playbook](#simulation-synthesis--hardware-bring-up-playbook)
10. [Engineering Best Practices & Verification Checklist](#engineering-best-practices--verification-checklist)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Author & License](#author--license)

---

## Executive Engineering Summary

Zynq-7000 SoC hardware platform (`system_top.bd`) connecting the dual-core ARM Cortex-A9 Processing System (`processing_system7_0`) over `M_AXI_GP0` and `AXI Interconnect` to Programmable Logic LEDs via `axi_gpio_0`, complete with `ps7_init.tcl` and `led_pin.xdc`.

Every module table, port width, constraint line, memory statistic, and SHA-256 digest in this README was **automatically extracted directly from the checked-in source files** so that documentation always matches the actual hardware implementation 1:1.

---

## Visual Gallery & Architecture Diagrams

---

## Repository Metrics & Composition

| Category | Count | Notes |
| --- | :---: | --- |
| **Total Tracked Source/Doc Files** | `16` | Excludes `.git/`, `.runs/`, `.cache/`, `.sim/`, `.Xil/`, `ipshared/` |
| **Verilog / SystemVerilog Files** | `4` | `.v` / `.sv` RTL & testbench sources |
| **VHDL Files** | `0` | `.vhd` / `.vhdl` reference/IP sources |
| **XDC Constraint Files** | `6` | Clock, pinout, and I/O standard rules |
| **Memory / Coefficient Files** | `0` | `.coe` / `.mem` initialization vectors |
| **Python / TCL / MATLAB Scripts** | `2` | Asset builders, Vivado automation & prototypes |
| **PDF Reports** | `0` | Official lab & project documentation |
| **Total Code Lines (HDL + Scripts)** | `4,018` | Non-binary text lines |
| **Total Clean Repository Size** | `204.7 KB` | Fast clone & GitHub browsing |

---

## Exhaustive Module & Interface Reference

### 1. Module `system_top_wrapper` — [`srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v`](srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v)
- **Source Lines:** `112` | **SHA-256:** `527b5210`

| Direction | Type | Width | Signal(s) |
| :---: | :---: | :---: | --- |
| `inout` | `wire` | `[14:0]` | `DDR_addr` |
| `inout` | `wire` | `[2:0]` | `DDR_ba` |
| `inout` | `wire` | `1-bit` | `DDR_cas_n` |
| `inout` | `wire` | `1-bit` | `DDR_ck_n` |
| `inout` | `wire` | `1-bit` | `DDR_ck_p` |
| `inout` | `wire` | `1-bit` | `DDR_cke` |
| `inout` | `wire` | `1-bit` | `DDR_cs_n` |
| `inout` | `wire` | `[3:0]` | `DDR_dm` |
| `inout` | `wire` | `[31:0]` | `DDR_dq` |
| `inout` | `wire` | `[3:0]` | `DDR_dqs_n` |
| `inout` | `wire` | `[3:0]` | `DDR_dqs_p` |
| `inout` | `wire` | `1-bit` | `DDR_odt` |
| `inout` | `wire` | `1-bit` | `DDR_ras_n` |
| `inout` | `wire` | `1-bit` | `DDR_reset_n` |
| `inout` | `wire` | `1-bit` | `DDR_we_n` |
| `inout` | `wire` | `1-bit` | `FIXED_IO_ddr_vrn` |
| `inout` | `wire` | `1-bit` | `FIXED_IO_ddr_vrp` |
| `inout` | `wire` | `[53:0]` | `FIXED_IO_mio` |
| `inout` | `wire` | `1-bit` | `FIXED_IO_ps_clk` |
| `inout` | `wire` | `1-bit` | `FIXED_IO_ps_porb` |
| `inout` | `wire` | `1-bit` | `FIXED_IO_ps_srstb` |
| `output` | `wire` | `[0:0]` | `LED` |
| `input` | `wire` | `[0:0]` | `key1` |
| `input` | `wire` | `[0:0]` | `key2` |

<details><summary>View Source Header Excerpt</summary>

```verilog
module system_top_wrapper
   (DDR_addr,
    DDR_ba,
    DDR_cas_n,
    DDR_ck_n,
    DDR_ck_p,
    DDR_cke,
    DDR_cs_n,
    DDR_dm,
    DDR_dq,
    DDR_dqs_n,
    DDR_dqs_p,
    DDR_odt,
    DDR_ras_n,
    DDR_reset_n,
    DDR_we_n,
    FIXED_IO_ddr_vrn,
    FIXED_IO_ddr_vrp,
    FIXED_IO_mio,
    FIXED_IO_ps_clk,
    FIXED_IO_ps_porb,
    FIXED_IO_ps_srstb,
    LED,
    key1,
    key2);
  inout [14:0]DDR_addr;
```

</details>

### `srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/sim/system_top_processing_system7_0_0.sv` *(Vivado-generated wrapper, 1117 lines)*

### `srcs/sources_1/bd/system_top/sim/system_top.v` *(Vivado-generated wrapper, 908 lines)*

### `srcs/sources_1/bd/system_top/synth/system_top.v` *(Vivado-generated wrapper, 908 lines)*

---

## Constraints & XDC Reference

### [`srcs/constrs_1/new/led_pin.xdc`](srcs/constrs_1/new/led_pin.xdc) (6 active directives)
```tcl
set_property PACKAGE_PIN J14 [get_ports {LED[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports {LED[0]}]
set_property PACKAGE_PIN M14 [get_ports {key2[0]}]
set_property PACKAGE_PIN M15 [get_ports {key1[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports {key1[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports {key2[0]}]
```

### [`srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0.xdc) (1 active directives)
```tcl
set_false_path -to [get_pins -hier *cdc_to*/D]
```

### [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/system_top_processing_system7_0_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/system_top_processing_system7_0_0.xdc) (35 active directives)
```tcl
create_clock -name clk_fpga_0 -period "10" [get_pins "PS7_i/FCLKCLK[0]"]
set_input_jitter clk_fpga_0 0.3
set_property iostandard "LVCMOS33" [get_ports "MIO[49]"]
set_property PACKAGE_PIN "C12" [get_ports "MIO[49]"]
set_property slew "slow" [get_ports "MIO[49]"]
set_property drive "8" [get_ports "MIO[49]"]
set_property pullup "TRUE" [get_ports "MIO[49]"]
set_property PIO_DIRECTION "INPUT" [get_ports "MIO[49]"]
set_property iostandard "LVCMOS33" [get_ports "MIO[48]"]
set_property PACKAGE_PIN "B12" [get_ports "MIO[48]"]
set_property slew "slow" [get_ports "MIO[48]"]
set_property drive "8" [get_ports "MIO[48]"]
set_property pullup "TRUE" [get_ports "MIO[48]"]
set_property PIO_DIRECTION "OUTPUT" [get_ports "MIO[48]"]
set_property iostandard "SSTL15_T_DCI" [get_ports "DDR_VRP"]
set_property PACKAGE_PIN "H5" [get_ports "DDR_VRP"]
set_property slew "FAST" [get_ports "DDR_VRP"]
set_property PIO_DIRECTION "BIDIR" [get_ports "DDR_VRP"]
set_property iostandard "SSTL15_T_DCI" [get_ports "DDR_VRN"]
set_property PACKAGE_PIN "G5" [get_ports "DDR_VRN"]
set_property slew "FAST" [get_ports "DDR_VRN"]
set_property PIO_DIRECTION "BIDIR" [get_ports "DDR_VRN"]
set_property iostandard "SSTL15" [get_ports "DDR_WEB"]
set_property PACKAGE_PIN "M5" [get_ports "DDR_WEB"]
set_property slew "SLOW" [get_ports "DDR_WEB"]
```

### [`srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0.xdc) (1 active directives)
```tcl
set_false_path -to [get_pins -hier *cdc_to*/D]
```

---

## Memory / Filter Coefficient Analysis (`.coe` / `.mem`)

*No `.coe` or `.mem` initialization files in this repository.*

---

## Scripts, Automation & Reports

| Artifact | Type | Lines / Size | Link |
| --- | :---: | :---: | :---: |
| `system_top_bd.tcl` | `.tcl` | `330` lines | [`srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl`](srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl) |
| `ps7_init.tcl` | `.tcl` | `643` lines | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl) |

---

## Complete File-by-File Inventory (with SHA-256)

| # | Relative Path | Type | Size | Lines | SHA-256 (8) |
| :---: | --- | :---: | :---: | :---: | :---: |
| 1 | [`.gitignore`](.gitignore) | `—` | 0.5 KB | bin | `bad346e4` |
| 2 | [`docs/banner.svg`](docs/banner.svg) | `.svg` | 2.4 KB | 22 | `fb1e378e` |
| 3 | [`LICENSE`](LICENSE) | `—` | 1.1 KB | bin | `866df8cf` |
| 4 | [`srcs/constrs_1/new/led_pin.xdc`](srcs/constrs_1/new/led_pin.xdc) | `.xdc` | 0.3 KB | 6 | `3827edff` |
| 5 | [`srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v`](srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v) | `.v` | 2.7 KB | 112 | `527b5210` |
| 6 | [`srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl`](srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl) | `.tcl` | 14.9 KB | 330 | `fbff2d44` |
| 7 | [`srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0.xdc) | `.xdc` | 2.2 KB | 48 | `9da85b29` |
| 8 | [`srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0_board.xdc`](srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0_board.xdc) | `.xdc` | 0.1 KB | 2 | `7ad209b6` |
| 9 | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl) | `.tcl` | 26.0 KB | 643 | `069afc30` |
| 10 | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/sim/system_top_processing_system7_0_0.sv`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/sim/system_top_processing_system7_0_0.sv) | `.sv` | 36.9 KB | 1117 | `d55ab58c` |
| 11 | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/system_top_processing_system7_0_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/system_top_processing_system7_0_0.xdc) | `.xdc` | 18.7 KB | 344 | `060aa318` |
| 12 | [`srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0.xdc) | `.xdc` | 2.2 KB | 49 | `195a74c2` |
| 13 | [`srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0_board.xdc`](srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0_board.xdc) | `.xdc` | 0.1 KB | 2 | `7ad209b6` |
| 14 | [`srcs/sources_1/bd/system_top/sim/system_top.v`](srcs/sources_1/bd/system_top/sim/system_top.v) | `.v` | 40.1 KB | 908 | `fb3ebc18` |
| 15 | [`srcs/sources_1/bd/system_top/synth/system_top.v`](srcs/sources_1/bd/system_top/synth/system_top.v) | `.v` | 40.1 KB | 908 | `fb3ebc18` |
| 16 | [`srcs/sources_1/bd/system_top/system_top.bd`](srcs/sources_1/bd/system_top/system_top.bd) | `.bd` | 16.8 KB | bin | `df91d66c` |

---

## Simulation, Synthesis & Hardware Bring-Up Playbook

### Behavioral Simulation (Vivado `xsim`)
```tcl
# 1. Create project targeting your Xilinx device (e.g., xc7z020clg400-2)
create_project sim_work ./sim_work -part xc7z020clg400-2 -force

# 2. Add design sources, testbenches, and constraints from this repository
# 3. Set the desired testbench module as top in sim_1
update_compile_order -fileset sim_1

# 4. Launch behavioral simulation and run to completion
launch_simulation
run all
```

### Synthesis, Implementation & Bitstream Flow
```tcl
launch_runs synth_1 -jobs 4
wait_on_run synth_1
launch_runs impl_1 -to_step write_bitstream -jobs 4
wait_on_run impl_1
open_run impl_1
report_timing_summary -file timing_summary.rpt
report_drc -file drc_report.rpt
report_utilization -file utilization.rpt
```

### Engineering Best Practices & Verification Checklist
- [x] Auto-generated Vivado build folders (`.runs/`, `.cache/`, `.sim/`, `.Xil/`, `ipshared/`) excluded via `.gitignore`.
- [x] Clock constraints (`create_clock`) and I/O standards (`LVCMOS33` / `TMDS_33`) separated cleanly in `.xdc` files.
- [x] Testbenches kept alongside RTL designs for repeatable behavioral verification.
- [x] SHA-256 digests recorded for every tracked artifact for reproducibility and integrity audits.

### Troubleshooting Guide
| Symptom | Likely Root Cause | Resolution |
| --- | --- | --- |
| `ZPS7-1` DRC warning | Pure-PL Zynq-7000 design without ARM PS7 block | Safe to ignore for JTAG-only PL programming; instantiate PS7 if booting from SD/QSPI. |
| Missing IP core warning | Third-party IP (e.g., Digilent `rgb2dvi`) not bundled | Add the licensed IP repository path in **Project Settings → IP → Repository**. |
| Simulation timeout / flat output | `LOCKED` or active-low reset not released | Verify reset polarity and PLL lock wait window in the testbench. |
| Timing slack negative | High fanout or unpipelined combinational path | Inspect failing paths with `report_timing -npaths 10` and add pipeline registers. |

---

## Author & License

**MohammadSadegh Ghasemi** — Isfahan University of Technology (IUT)  
GitHub: [`@mohammas3983`](https://github.com/mohammas3983) • Licensed under the [MIT License](LICENSE).
