<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="Zynq-7000 PS–PL AXI GPIO Design" width="100%" />
  <br/><br/>
  [![License](https://img.shields.io/badge/License-MIT-6366F1?style=for-the-badge)](LICENSE)
  <p><strong>فارسی</strong> | <a href="README.md">English Documentation</a></p>
</div>

---

## معماری سیستم

```mermaid
flowchart LR
    PS7["Zynq PS7 (ARM)"] -- "AXI" --> IC["AXI Interconnect"]
    IC --> GPIO["AXI GPIO"]
    GPIO --> LED["PL LEDs (led_pin.xdc)"]
```

## فایل‌های کلیدی
- `system_top.bd` و `system_top_bd.tcl`: بلوک دیزاین کامل PS–PL روی Zynq-7000
- `system_top_wrapper.v`: رپر سطح بالای Verilog
- `led_pin.xdc`: قید پایه‌های LED روی بخش PL
- `ps7_init.tcl`: اسکریپت مقداردهی اولیه PS7


---

<div align="center">
  <strong>محمدصادق قاسمی</strong> — دانشگاه صنعتی اصفهان | گیت‌هاب: <a href="https://github.com/mohammas3983">@mohammas3983</a>
</div>

</div>
