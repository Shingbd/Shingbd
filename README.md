# Li Yuqiao

**Embedded Software Engineer** — robot middleware & audio/video systems on Linux.
Based in Shanghai · B.Eng. Electronic Information Engineering, Yan'an University (Class of 2027)

I build the software that connects robot hardware to the rest of the system: device middleware on RK3588, real-time actuator control over DDS, and hardware-accelerated video pipelines. I also contribute to open source and ship my own products end to end.

## Highlights

- **Robot middleware (internship, Shanghai Zhuoyide)** — core developer of an RK3588 robot SDK that gives cameras, IMU, gamepad and battery boards one unified Cyclone DDS interface; full-chain testing with 0 frame loss and 0 publish errors.
- **Actuator control (internship, Hangzhou Lingbu)** — C++17 / Cyclone DDS SDK driving 35 motors in real time at 200 Hz.
- **9-channel vehicle NVR (technical lead)** — FFmpeg + Rockchip MPP pipeline with zero-copy frame handling and RTSP streaming; H.265 cut bandwidth by 14.4%–18.8%.
- **Open source** — contributor to [Zephyr RTOS](https://github.com/zephyrproject-rtos/zephyr/pull/127169): fixed `port_get_direction` in the GPIO emulation driver and the two vendor drivers the extended test exposed.
- **Indie product** — [Levain](https://invest.shingbd.cfd), a personal investment dashboard (TypeScript / Node.js / PostgreSQL) with exchange sync and an MCP server listed on the official MCP Registry — designed, built and operated solo.

## Featured projects

- [Hipl](https://github.com/Shingbd/Hipl) — high-performance data and real-time control runtime for robotics (C++)
- [duet](https://github.com/Shingbd/duet) — local-first Rust TUI for human–AI development: structured tasks, isolated worktrees, immutable diff review
- [Levain](https://invest.shingbd.cfd) — the investment dashboard above, live in production (source repository is private)
- [smart-gateway](https://github.com/Shingbd/smart-gateway) — smart-home gateway bridging MQTT / Modbus / Zigbee, 100k+ log lines/sec (C, Linux)
- [IP-Camera](https://github.com/Shingbd/IP-Camera) — RK3576 IP camera with on-device AI detection of abnormal human behavior

## Tech

C / C++17·20 · Python · Rust · Linux (multithreading, IPC) · Cyclone DDS · ROS · Zephyr / FreeRTOS · FFmpeg · Rockchip MPP · V4L2 · STM32 · Docker · PostgreSQL

## Contact

shingbd@outlook.com
