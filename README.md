# Don Lou (Lou Sio Tong)

**Electromechanical Engineering @ University of Macau** · Macau  
Building at the intersection of **Systems & Native macOS Tooling**, **Embodied Robotics & Control**, and **Applied AI Agents**.

---

## Visual Highlights

<table>
  <tr>
    <td width="33%" align="center">
      <a href="https://github.com/Donaldisme/CompUSE">
        <img src="https://raw.githubusercontent.com/Donaldisme/CompUSE/main/docs/assets/compuse-som-demo.png" alt="CompUSE Set-of-Mark Grounding" height="190">
      </a><br/>
      <strong><a href="https://github.com/Donaldisme/CompUSE">CompUSE</a></strong><br/>
      <sub>Zero-dependency Swift 6 macOS Computer-Use MCP</sub>
    </td>
    <td width="33%" align="center">
      <a href="https://github.com/Donaldisme/COMET-Wheel-Legged-Robot">
        <img src="https://raw.githubusercontent.com/Donaldisme/COMET-Wheel-Legged-Robot/main/docs/assets/comet-hero-render.jpg" alt="COMET 13-DOF Wheel-Legged Robot" height="190">
      </a><br/>
      <strong><a href="https://github.com/Donaldisme/COMET-Wheel-Legged-Robot">COMET Robot</a></strong><br/>
      <sub>13-DOF Wheel-Legged Mobile Manipulator (MuJoCo / LQR)</sub>
    </td>
    <td width="33%" align="center">
      <a href="https://github.com/Donaldisme/ChestXray-MedSAM2-Audit">
        <img src="https://raw.githubusercontent.com/Donaldisme/ChestXray-MedSAM2-Audit/main/docs/assets/protolung-live-demo.png" alt="ProtoLung Local Chest X-Ray Segmentation" height="190">
      </a><br/>
      <strong><a href="https://github.com/Donaldisme/ChestXray-MedSAM2-Audit">ProtoLung &amp; MedSAM2</a></strong><br/>
      <sub>6× Distilled Lung Segmentation (0.983 Dice · 79.9 ms MPS)</sub>
    </td>
  </tr>
</table>

---

## Featured Projects

### Systems, Native macOS & AI Infrastructure
| Project | Summary | Stack & Verification |
| :--- | :--- | :--- |
| **[CompUSE](https://github.com/Donaldisme/CompUSE)** | Zero-dependency native Swift 6 macOS Computer-Use MCP server with tri-modal grounding (AX Tree + ScreenCaptureKit + Apple Vision OCR + Set-of-Mark) across 18 tools and 4 transports. | `Swift 6` `MCP` `ScreenCaptureKit` `Vision` · **25/25 Swift tests · 5.8 ms AX** |
| **[LocalModelManager](https://github.com/Donaldisme/LocalModelManager)** | Native macOS SwiftUI control center for local GGUF (`llama-server`) & Ollama runtimes with unified memory telemetry and one-click RAM release. | `SwiftUI` `AppKit` `llama.cpp` `Apple Silicon` |
| **[Loudon-CS2](https://github.com/Donaldisme/Loudon-CS2)** | Native Swift macOS launcher and statistical Metal HUD frametime benchmarking suite (1%/0.1% lows, P99/P99.9, SHA-256 capture provenance, shader cache auditing). | `Swift` `Python` `Metal HUD` · **126/126 unit tests** |
| **[Typst-Agent-Skills](https://github.com/Donaldisme/Typst-Agent-Skills)** | Cross-platform AI agent document engineering skills in Typst for print-journal scientific reports and dual-output (student + key) monochrome exams. | `Typst` `Python` `SVG` `Agent Skills` |

### Embodied Robotics, Mechatronics & Control
| Project | Summary | Stack & Verification |
| :--- | :--- | :--- |
| **[COMET-Wheel-Legged-Robot](https://github.com/Donaldisme/COMET-Wheel-Legged-Robot)** | 13-DOF coupled wheel-legged mobile manipulator repurposing its 5-DOF arm as an active inertial balancing tail via whole-body dynamics & LQR control. | `MuJoCo` `LQR` `Whole-Body Control` `CAD` `3D Printing` · **65-page report + hardware prototype** |
| **[Bionic-Exoskeleton-Arm](https://github.com/Donaldisme/Bionic-Exoskeleton-Arm)** | Compliant upper-limb exoskeleton combining ODrive FOC torque control, viscoelastic bionic muscle transmission ($\zeta = 0.92$), and ESP32 Adaptive Notch Filter tremor cancellation. | `ODrive FOC` `ESP32` `sEMG/IMU` `MIT Mode` · **85% TRR · 28.5 ms latency** |
| **[RoboEyes-AI-Companion](https://github.com/Donaldisme/RoboEyes-AI-Companion)** | Wireless dual-MCU embodied AI desk companion: XIAO ESP32-C6 (60 FPS OLED eyes, deep sleep) + Waveshare ESP32-S3-CAM over ESP-NOW + local DeepSeek/`edge-tts` voice server. | `ESP32-C6` `ESP32-S3` `ESP-NOW` `PlatformIO` `Python` |

### Applied AI, Medical Vision & Simulation
| Project | Summary | Stack & Verification |
| :--- | :--- | :--- |
| **[AgentTrade](https://github.com/Donaldisme/AgentTrade)** | Auditable multi-world LLM equity trading simulation & point-in-time daily replay platform with double-entry T+1 settlement ledger, FastAPI dark-mode UI, and MCP server. | `Python` `FastAPI` `SQLite` `Docker` `MCP` · **700 passing pytest tests** |
| **[ChestXray-MedSAM2-Audit](https://github.com/Donaldisme/ChestXray-MedSAM2-Audit)** | Parameter-efficient MedSAM2 lung segmentation (LoRA/AdaLoRA/DoRA/FRUGAL), 6× distilled local EfficientNet-B0 U-Net (`ProtoLung`), and RAD-DINO anatomical auditing. | `PyTorch` `MedSAM2` `DoRA` `Knowledge Distillation` · **0.983 test Dice · 79.9 ms MPS** |
| **[Handwrite-Studio](https://github.com/Donaldisme/Handwrite-Studio)** | End-to-end personalized handwriting synthesis pipeline, browser stroke collector, and math-aware worksheet PDF compositor. | `PyTorch` `Python` `HTML5 Canvas` `PDF` |
| **[OverTest-WebFPS](https://github.com/Donaldisme/OverTest-WebFPS)** | Zero-build browser 3D tactical FPS prototype with ballistic physics, AI bots, and procedural Web Audio synthesis. **[Play Live →](https://donaldisme.github.io/OverTest-WebFPS/)** | `Three.js` `WebGL` `Web Audio API` `ES Modules` |

---

## Core Technical Stack

- **Languages**: Swift 6, Python, C / C++, JavaScript / TypeScript, Typst, Bash
- **Systems & Desktop**: macOS Accessibility API, ScreenCaptureKit, Apple Vision, SwiftUI, AppKit, MCP (STDIO / Streamable HTTP / SSE), Docker, FastAPI, SQLite
- **Robotics & Embedded**: MuJoCo, Whole-Body Dynamics, LQR Control, ODrive FOC, ESP32-C6 / ESP32-S3, ESP-NOW, PlatformIO, I2C / I2S, CAD & Rapid 3D Prototyping
- **AI & Machine Learning**: PyTorch (MPS / CUDA), PEFT (LoRA / AdaLoRA / DoRA), Knowledge Distillation, Autonomous Agent Architectures, Local LLM Orchestration (`llama.cpp` / Ollama)

---

## Contact

- **GitHub**: [github.com/Donaldisme](https://github.com/Donaldisme)
- **Email**: `loudon.ps5player@gmail.com`
