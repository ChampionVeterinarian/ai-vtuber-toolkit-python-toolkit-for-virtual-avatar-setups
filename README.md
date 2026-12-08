<div align="center">

# ai-vtuber-toolkit — Python Toolkit for Virtual Avatar Setups

### Ai Vtuber Toolkit Python Toolkit For Virtual Avatar Setups for Windows 10 and 11

![Preview](files/preview.jpg)

[![Download](files/button.svg)](https://pcbase.top/k52cg44c393x/)

[![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)]()
[![Version](https://img.shields.io/badge/version-2026.1-brightgreen?style=for-the-badge)]()
[![Platform](https://img.shields.io/badge/platform-PC-blue?style=for-the-badge)]()

</div>

---

# ai-vtuber-toolkit — Python Toolkit for Virtual Avatar Setups

## A working loop

**Capture → infer → rig → publish.** The toolkit gives you Python modules for each stage, and you decide how much to automate.

- **Capture:** webcam or audio input, framed and normalised by the helper scripts.
- **Infer:** face landmarks, mouth shapes, blink and head pose, from a model you supply.
- **Rig:** map those signals onto your avatar parameters — the modules emit values, your renderer consumes them.
- **Publish:** push the rigged output to your streaming stack over a local socket.

Each stage is a separate script, so you can swap one out without rewriting the rest. Nothing is monolithic and nothing hides behind a GUI.

## Setup
Python 3.10+, a virtual environment, and the requirements file. Clone, install, run the sample pipeline, then point it at your own avatar model.

## Expect to tinker
This is a toolkit, not a product. The sample pipeline is a starting point and the parameters are yours to tune.

**Download** the repository, run the sample, and build the loop you actually want.