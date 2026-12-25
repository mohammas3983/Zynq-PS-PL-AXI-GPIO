<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="طراحی سخت‌افزاری ارتباط PS–PL با AXI GPIO روی Zynq-7000" width="100%" />
  <br/><br/>
  <a href="#فهرست-کامل-فایل‌ها"><img alt="Files" src="https://img.shields.io/badge/Files-16-34d399?style=for-the-badge" /></a>
  <a href="#مرجع-ماژول‌های-rtl"><img alt="HDL" src="https://img.shields.io/badge/HDL-4-a78bfa?style=for-the-badge" /></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-6366f1?style=for-the-badge" /></a>
  <p><strong>فارسی</strong> | <a href="README.md">English Documentation (مستندات کامل)</a></p>

</div>

---

## معرفی جامع پروژه

پلتفرم سخت‌افزاری Zynq-7000 متصل‌کننده پردازنده ARM Cortex-A9 (`PS7`) به LEDهای بخش PL از طریق گذرگاه AXI و هسته `axi_gpio_0` همراه با `ps7_init.tcl` و `led_pin.xdc`.

تمام جداول ماژول‌ها، پورت‌ها، پارامترها، قیدهای `.xdc`، آمار فایل‌های `.coe/.mem` و هش‌های SHA-256 **مستقیماً از سورس واقعی داخل مخزن استخراج شده‌اند**.

---

## آمار و ساختار مخزن

| شاخص | مقدار |
| --- | :---: |
| **کل فایل‌های تمیز** | `16` |
| **فایل‌های Verilog / SystemVerilog** | `4` |
| **فایل‌های VHDL** | `0` |
| **فایل‌های قید XDC** | `6` |
| **فایل‌های حافظه/ضریب (`.coe/.mem`)** | `0` |
| **اسکریپت‌های Python / TCL / MATLAB** | `2` |
| **گزارش‌های PDF** | `0` |
| **مجموع خطوط کد (HDL + اسکریپت)** | `4,018` |
| **حجم کل مخزن** | `204.7 KB` |

---

## مرجع ماژول‌های RTL

### 1. ماژول `system_top_wrapper` — [`srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v`](srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v) (`112` خط | SHA-256: `527b5210`)

| جهت | نوع | عرض | سیگنال |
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

---

## فهرست کامل فایل‌ها

| # | مسیر فایل | نوع | حجم | SHA-256 |
| :---: | --- | :---: | :---: | :---: |
| 1 | [`.gitignore`](.gitignore) | `—` | `0.5 KB` | `bad346e4` |
| 2 | [`docs/banner.svg`](docs/banner.svg) | `.svg` | `2.4 KB` | `fb1e378e` |
| 3 | [`LICENSE`](LICENSE) | `—` | `1.1 KB` | `866df8cf` |
| 4 | [`srcs/constrs_1/new/led_pin.xdc`](srcs/constrs_1/new/led_pin.xdc) | `.xdc` | `0.3 KB` | `3827edff` |
| 5 | [`srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v`](srcs/sources_1/bd/system_top/hdl/system_top_wrapper.v) | `.v` | `2.7 KB` | `527b5210` |
| 6 | [`srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl`](srcs/sources_1/bd/system_top/hw_handoff/system_top_bd.tcl) | `.tcl` | `14.9 KB` | `fbff2d44` |
| 7 | [`srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0.xdc) | `.xdc` | `2.2 KB` | `9da85b29` |
| 8 | [`srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0_board.xdc`](srcs/sources_1/bd/system_top/ip/system_top_axi_gpio_0_0/system_top_axi_gpio_0_0_board.xdc) | `.xdc` | `0.1 KB` | `7ad209b6` |
| 9 | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/ps7_init.tcl) | `.tcl` | `26.0 KB` | `069afc30` |
| 10 | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/sim/system_top_processing_system7_0_0.sv`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/sim/system_top_processing_system7_0_0.sv) | `.sv` | `36.9 KB` | `d55ab58c` |
| 11 | [`srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/system_top_processing_system7_0_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_processing_system7_0_0/system_top_processing_system7_0_0.xdc) | `.xdc` | `18.7 KB` | `060aa318` |
| 12 | [`srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0.xdc`](srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0.xdc) | `.xdc` | `2.2 KB` | `195a74c2` |
| 13 | [`srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0_board.xdc`](srcs/sources_1/bd/system_top/ip/system_top_rst_ps7_0_100M_0/system_top_rst_ps7_0_100M_0_board.xdc) | `.xdc` | `0.1 KB` | `7ad209b6` |
| 14 | [`srcs/sources_1/bd/system_top/sim/system_top.v`](srcs/sources_1/bd/system_top/sim/system_top.v) | `.v` | `40.1 KB` | `fb3ebc18` |
| 15 | [`srcs/sources_1/bd/system_top/synth/system_top.v`](srcs/sources_1/bd/system_top/synth/system_top.v) | `.v` | `40.1 KB` | `fb3ebc18` |
| 16 | [`srcs/sources_1/bd/system_top/system_top.bd`](srcs/sources_1/bd/system_top/system_top.bd) | `.bd` | `16.8 KB` | `df91d66c` |

---

## راهنمای اجرا و عیب‌یابی

- فایل‌های RTL و تست‌بنچ‌ها را در یک پروژه Vivado هدف قرار داده و `Behavioral Simulation` یا `Synthesis → Implementation → Bitstream` را اجرا کنید.
- هشدار `ZPS7-1` در طراحی‌های تمام-PL روی Zynq-7000 طبیعی است و مانع پروگرم کردن از طریق JTAG نیست.
- تمام پوشه‌های بیلد سنگین Vivado و `ipshared/` توسط `.gitignore` حذف شده‌اند.

---

<div align="center"><strong>محمدصادق قاسمی</strong> — دانشگاه صنعتی اصفهان | گیت‌هاب: <a href="https://github.com/mohammas3983">@mohammas3983</a> | لایسنس MIT</div>
</div>