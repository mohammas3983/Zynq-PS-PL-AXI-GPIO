<div align="center">
  <img src="docs/banner.svg" alt="Zynq-7000 PS–PL AXI GPIO Design" width="100%" />
  <br/><br/>
  [![License](https://img.shields.io/badge/License-MIT-6366F1?style=for-the-badge)](LICENSE)
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی</a></p>
</div>

---

## Architecture Overview

```mermaid
flowchart LR
    PS7["Zynq PS7<br/>(ARM Cortex-A9)"] -- "M_AXI_GP0" --> IC["AXI Interconnect"]
    RST["proc_sys_reset<br/>(100 MHz)"] --> IC
    IC --> GPIO["AXI GPIO<br/>(axi_gpio_0)"]
    GPIO --> LED["PL LEDs<br/>(led_pin.xdc)"]
```

## Key Files

| File | Description |
| --- | --- |
| `srcs/sources_1/bd/system_top/system_top.bd` | Full Zynq-7000 PS–PL Block Design |
| `srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl` | TCL script to recreate the Block Design |
| `srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v` | Top-level HDL wrapper |
| `srcs/constrs_1/new/led_pin.xdc` | Physical LED pin constraints on PL |
| `srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl` | PS7 initialization script for hardware bring-up |


---

<div align="center">
  <strong>MohammadSadegh Ghasemi</strong> — Isfahan University of Technology (IUT)<br/>
  GitHub: <a href="https://github.com/mohammas3983">@mohammas3983</a>
</div>
