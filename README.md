### Hi, I'm 林子揚 (Roy) 👋

**Hardware × software.** I design PCBs with AI agents and scripts, build IoT / embedded systems (ESP32, nRF, Raspberry Pi), and send fixes upstream: the Linux kernel, Raspberry Pi tools, and the open-source EDA tools I run into along the way.



---

#### 🔧 Featured

| Project | What it is |
|---|---|
| [**kicad-scripted-pcb**](https://github.com/YORROY123/kicad-scripted-pcb) | Three KiCad 10 boards written entirely as Python: schematic → ERC → netlist check → datasheet design review → placement → freerouting → DRC → Gerber/BOM/CPL. Byte-for-byte reproducible builds, ngspice simulations, a 2-D field solver for trace impedance. |
| [**easyeda-pro-extension-notes**](https://github.com/YORROY123/easyeda-pro-extension-notes) | Field notes on EasyEDA Pro's extension host: why side-loaded extensions never activate after a restart, and how to get evidence when they don't. 中英雙語。 |
| [**usbc-5v-to-3v3-ldo**](https://github.com/YORROY123/usbc-5v-to-3v3-ldo) | A USB-C 5 V → 3.3 V board designed end-to-end by an AI agent. |
| [**selfhosted-llm-toolkit**](https://github.com/YORROY123/selfhosted-llm-toolkit) | Connect a self-hosted OpenAI-compatible LLM (vLLM / LiteLLM / Ollama) to coding agents, a web UI and a terminal chat. |
| [**iot-energy-cloud**](https://github.com/YORROY123/iot-energy-cloud) | Multi-tenant IoT energy-management platform (EMQX + InfluxDB + FastAPI). |

#### 🎥 In action

<table>
<tr>
<td width="50%" valign="top"><img src="assets/so101_arm.gif" alt="SO-ARM101 picking up an object"><br><sub><b>SO-ARM101 arm</b>: picking up and placing an object on the bench (3× speed)</sub></td>
<td width="50%" valign="top"><img src="assets/people_flow.gif" alt="People-flow counting replay"><br><sub><b>People-flow counter</b>: YOLO11n detection + line crossing, counting people in and out of a doorway</sub></td>
</tr>
<tr>
<td colspan="2"><img src="assets/so101_grasp_ui.gif" alt="SO-ARM101 grasp pipeline dashboard"><br><sub><b>SO-ARM101 grasp pipeline</b>: top-down camera → SAM 3.1 segmentation → table localisation → GraspGenX planning → 3-D digital twin → execution (4× speed)</sub></td>
</tr>
<tr>
<td colspan="2"><img src="assets/av_electronics_class.jpg" alt="Audio-visual electronics soldering class" width="60%"><br><sub><b>視聽電子丙級 (Audio-Visual Electronics, Level C) class</b>: hands-on soldering and bench testing of amplifier / tone-control boards</sub></td>
</tr>
</table>

#### 🐧 Linux kernel & Raspberry Pi

- **[raspberrypi/linux](https://github.com/raspberrypi/linux)**: writeback overlay plane zpos range in vc4 ([#7800](https://github.com/raspberrypi/linux/pull/7800), merged); `Reported-by` on the hevc_d log-flooding fix merged in [#7780](https://github.com/raspberrypi/linux/pull/7780)
- **[raspberrypi/utils](https://github.com/raspberrypi/utils)**: raspinfo on current images ([#218](https://github.com/raspberrypi/utils/pull/218)), otpset on BCM2712 ([#219](https://github.com/raspberrypi/utils/pull/219)); **[rpi-eeprom](https://github.com/raspberrypi/rpi-eeprom)**: `EDITOR` with arguments ([#908](https://github.com/raspberrypi/rpi-eeprom/pull/908))
- **Patches on the kernel mailing lists** (as Lin Tzu Yang): nvmet configfs overflow, USB gadget f_uac1, ASoC hdmi-codec, vc4 HDMI, HID multitouch, pinctrl-rp1, Raspberry Pi PiSP; `Tested-by` on configfs and v3d fixes. Bugs found on real hardware and with KASAN/lockdep in QEMU.
- **[igt-gpu-tools](https://gitlab.freedesktop.org/drm/igt-gpu-tools)**: test fixes for Arm/vc4 KMS, reviewed by Intel maintainers

#### 🌍 Open-source contributions

- **[freerouting](https://github.com/freerouting/freerouting)**: 5 merged PRs, including trace neck-down ignoring the minimum width ([#974](https://github.com/freerouting/freerouting/pull/974), [#979](https://github.com/freerouting/freerouting/pull/979)) and MCP `structuredContent` ([#1020](https://github.com/freerouting/freerouting/pull/1020))
- **[KiCad](https://gitlab.com/kicad/code/kicad)**: found that the Specctra DSN export inflates rounded-rect pads ([#25751](https://gitlab.com/kicad/code/kicad/-/work_items/25751), fixed upstream as high priority)
- **[KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server)**: 5 merged PRs fixing routing and placement tools
- **[FluidNC](https://github.com/bdring/FluidNC)**: swapped MISO/MOSI arguments for SPI Ethernet PHYs ([#1835](https://github.com/bdring/FluidNC/pull/1835))
- **[easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent)**: 14 merged PRs, including the schematic-frame y-sign bug ([#238](https://github.com/zhoushoujianwork/easyeda-agent/pull/238)), a native Windows installer ([#229](https://github.com/zhoushoujianwork/easyeda-agent/pull/229)) and fixes for CI on dev versions ([#232](https://github.com/zhoushoujianwork/easyeda-agent/pull/232))
- Bug reports to **Espressif** ([esp-eth-drivers#178](https://github.com/espressif/esp-eth-drivers/issues/178), W5500 reset timing) and **EasyEDA** ([easyeda-api-skill#18](https://github.com/easyeda/easyeda-api-skill/issues/18), extension activation)

#### 🛠 Tools

KiCad · EasyEDA Pro · ngspice · freerouting · C / Linux kernel · QEMU + KASAN · Python · Go · ESP-IDF / Arduino · Zephyr (nRF) · FastAPI · MQTT · Flutter

---

<sub>Every board here passes ERC/DRC, but none has been manufactured yet. Checks are scripted; the final review is human.</sub>
