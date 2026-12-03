<h1 align="center">Saksham Srivastava</h1>

<p align="center">
  <b>Computer Engineering @ University of South Florida, May 2027</b><br/>
  FPGA tooling · embedded firmware · LLM agents in production
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sakshamsriv"><img src="https://img.shields.io/badge/LinkedIn-sakshamsriv-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:sakshamsrivaastava@gmail.com"><img src="https://img.shields.io/badge/Email-sakshamsrivaastava%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://sakshamsri.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-sakshamsri.vercel.app-111111?style=flat&logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>

I like the layers most people never see. I wrote an FPGA toolchain whose bitstreams run on real Zynq silicon, I write firmware for a 10-sensor BLE wearable, and I put LLM agents into production for real businesses. Based in Tampa, FL; open to new-grad roles starting June 2027.

## Right now

- **[Helion](https://github.com/helion-fpga/helion)**: an open-source FPGA flow I wrote in Rust, from SystemVerilog/VHDL to bitstream (30 crates, 1,200+ commits).
  - Helion-only bitstreams close timing at **100 MHz on a Zynq-7020** with 86% BRAM / 87% DSP, and boot an Ibex RISC-V SoC.
  - Synthesizes PicoRV32 **8.9x faster than Yosys** with 12% fewer LUTs; 7-series frames are bit-exact vs prjxray.
- **USF SHIELD Lab**: Zephyr firmware on an nRF52840 that streams 10 sensors at 40 BLE frames/s with **0% frame loss** for a head-impact-detecting mouthguard.
- **USF AICC Lab**: features for a production AI tutor used by **20,000+ students**, including a 40% cut in Gemini latency.

## Recently

- **AeroLot.ai, Software Engineering Intern** (Aug – Dec 2026): shipped 12 LLM agents and 33 Autopilot rules for car dealerships, with RAG on Qdrant, LangGraph state that carries across web, SMS, and voice, and a propose/approve/undo loop across 5 risk tiers so no agent write lands unreviewed.

## Featured projects

| Project | What it does | Built with |
|---|---|---|
| [**myMiami**](https://github.com/saksham-45/shellhacks-2026) · 2nd Place, ShellHacks 2026 | Immigrant-first iOS guide to Miami-Dade services, hands-free in 10 languages | Swift, SwiftUI, Gemini, App Intents |
| [**MoodScope**](https://github.com/saksham-45/MoodScope) · 1st Place, HealthHacks | Real-time emotion detection at ~30 ms/frame on a Raspberry Pi 4 | TensorFlow Lite (INT4), OpenCV |
| [**AI DJ Mixer**](https://github.com/saksham-45/automix) · [live demo](https://huggingface.co/spaces/saksss/automix) | Neural DJ: a decision network picks one of 18 transitions, an LSTM shapes the curve | PyTorch, Librosa, Demucs |
| [**Stream**](https://github.com/saksham-45/streammm) | Native-resolution remote desktop at 30 fps, up to 4K | Rust, H.264, Cloudflare Durable Objects |
| [**ShowOnce**](https://github.com/saksham-45/showonce) · Meta AI Hackathon 2026 | Live AI coach that learns a physical skill from one video | Next.js, SAM 3.1, Muse |
| [**HLS Matrix-Multiply**](https://github.com/saksham-45/hls-matrix-multiply) | Zynq-7020 accelerator that meets a 10 ns clock at II=1 | C++ HLS, AXI, Vivado |
| [**Mathon**](https://github.com/saksham-45/Mathon) | Scientific-computing DSL compiled to LLVM IR and JIT-run, with autodiff | Python, llvmlite |
| [**visualizzer**](https://github.com/saksham-45/visualizzer) · [live demo](https://visualizzer.vercel.app/) | Audio-reactive visuals from a 2048-point FFT at 60 fps | JavaScript, WebGL2 |

More: [ZedBoard VHDL datapaths](https://github.com/saksham-45/zedboard-vhdl-datapaths) · [Perfectable](https://github.com/saksham-45/perfectable) · [isomercount](https://github.com/saksham-45/isomercount) · [introvertensemble](https://github.com/saksham-45/introvertensemble)

## Open source and leadership

- **50+ merged PRs** across 20+ repos, including docker-android (15k+ stars) and LMMS (10.7k stars), where I added a 147-tool MCP server for voice control.
- **Awards:** 1st Place, HealthHacks · 2nd Place, ShellHacks 2026 · 2x HacktheBay CTF runner-up
- **Leadership:** Tech Lead, White Hatters · founder of Covid-Help (40,000+ users, 15+ volunteer engineers) · Greenpeace India project intern (50,000+ petition signatures)

## Stack

**Hardware:** `SystemVerilog` `VHDL` `C++ HLS` `Vivado` `Verilator` `Zynq` `nRF52840` `Zephyr`<br/>
**Systems:** `Rust` `C` `C++` `Python` `Bash` `Linux` `Docker` `Git`<br/>
**AI & web:** `PyTorch` `LangGraph` `RAG` `MCP` `TypeScript` `Next.js` `FastAPI` `PostgreSQL` `Swift`
