![Alphan Özcan · Robotics, Applied ML & Open Source](./assets/profile-banner.svg)

[Portfolio](https://alphan.gen.tr) · [LinkedIn](https://linkedin.com/in/alphan-%C3%B6zcan-38a5a120b) · [Kaggle](https://kaggle.com/alphanzcan) · [Email](mailto:alphanozcan@proton.me)

I’m Alphan, a student and developer based in İzmir, Türkiye. My favorite part of a project is the moment it stops behaving like the demo: the robot misses a turn, the model confuses two rhythms, or the backend goes away. That’s usually when I find out what I actually built.

[Robotics](#robotics) · [Applied ML](#applied-ml) · [Software](#software) · [On the workbench](#on-the-workbench) · [Open source](#open-source)

## Robotics

### [CYBERRCORE · WRO Future Engineers](https://github.com/alphan3231/WRO2026_FE_CYBERRCORE)

An autonomous car with Ackermann steering, a custom 3D-printed drivetrain, and a Raspberry Pi Pico 2 W H as its main controller. The ESP32-CAM handles vision, while ultrasonic sensors and a gyro help the car estimate where it is and how it’s turning.

The repo is also a build log: it has the CAD, wiring, firmware, and a browser simulator with virtual sensors. The simulator gives us a repeatable way to try a change before putting the robot back on the track.

<a href="https://github.com/alphan3231/WRO2026_FE_CYBERRCORE/tree/main/simulator">
  <img src="https://raw.githubusercontent.com/alphan3231/WRO2026_FE_CYBERRCORE/main/simulator/output/playwright/simulator-drive-chase.png" width="720" alt="CYBERRCORE browser simulator showing the car, track, and virtual sensor rays">
</a>

## Applied ML

| Project | What I worked on |
| :--- | :--- |
| **12-lead ECG classification** | Co-developed a classifier for heart rhythms. When different rhythms kept getting mixed up, we went back to the signals and labels instead of just tuning for a higher score. |
| [**BI-RADS categorization**](https://github.com/alphan3231/birads_categorization_with_efficient_net) | Explored mammogram categorization with EfficientNet. |
| **Underwater edge AI** | Worked with YOLOv11, a Raspberry Pi 5, and a Coral TPU. The challenge was getting the model to run on the hardware it was meant for, not just in a notebook. |

## Software

- [**OpenSight**](https://github.com/alphan3231/OpenSight) is a browser-based tool for labeling computer-vision datasets. It combines a bounding-box editor with YOLO-assisted suggestions, so you can correct a proposed label instead of drawing every box from scratch.
- [**chaosProxy**](https://github.com/alphan3231/chaosProxy) is a Go reverse proxy for experimenting with latency, failures, and cached fallbacks in systems you control. It turns “what happens if the backend goes down?” into something you can test.
- **CrasAI** is a project I co-founded. I work on the backend. Building it has made me pay more attention to how people use a feature, not just whether the feature works. [More on my portfolio](https://alphan.gen.tr).

## On the workbench

**A 1420 MHz radio telescope.** I’m building a hydrogen-line receiver with friends. We’ve worked on the receiver electronics and used existing observations to develop the Python signal-processing pipeline. The next milestone is a spectrum from our own setup that we can reproduce.

## Open source

I like contributions with a clear before and after: a bug a test can catch, an example that actually runs, or a doc that tells you what you need before you hit an error.

- [**Haxe**](https://github.com/HaxeFoundation/haxe/pull/13281): pointed readers to the right API for writing to an output stream.
- [**env**](https://github.com/caarlos0/env/pull/468): fixed how configuration parsing handles types that decode their own text.
- [**pytest-xdist**](https://github.com/pytest-dev/pytest-xdist/pull/1481): documented the rsync deprecation where remote-worker users would see it.

[Browse my merged pull requests ↗](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aalphan3231&type=issues)

<details>
<summary><b>Tools I reach for</b></summary>

| When I’m working on… | I usually reach for… |
| :--- | :--- |
| Models and signals | Python, PyTorch, YOLO |
| Robots and prototypes | ROS 2, MicroPython, Raspberry Pi |
| Backends and tooling | Go, Python, PostgreSQL, Docker |
| Web interfaces | TypeScript, React, Next.js |

</details>
