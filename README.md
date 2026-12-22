# Andrew Azelton
**Clinical AI for austere and operational medicine**

I build and test clinical decision support that works offline, from a wearable dose assistant to a guideline reference. Doses come only from clinician-signed content, never from a language model. Methods, results and known limitations are published.

[EdgeCDSS](https://cdss.arcanekg.com) · [AI-AMP](https://ai-in-austere-medicine-project.github.io) · [Substack](https://aiamp.substack.com) · [LinkedIn](https://www.linkedin.com/in/andrew-azelton)

## Current work

| Project | What it is |
| --- | --- |
| [EdgeCDSS v6](https://github.com/AI-in-Austere-Medicine-Project/pi-cloud-cdss)<br>Research beta | Decision support for a clinician managing a patient. Life threats go to clinician-signed cards, guideline findings link to their source page, and every dose is handled by Pocket. [Try it](https://cdss.arcanekg.com) |
| [EdgeCDSS Pocket](https://github.com/AI-in-Austere-Medicine-Project/edgecdss-pocket)<br>Released | Wearable voice dose assistant. Fixed vocabulary, read-back and confirm, clinician-signed doses, no language model. [Try it](https://cdss.arcanekg.com) |

Research prototypes for simulated scenarios. Not validated for clinical use. Not for patient care.

## What I do

- **Safety engineering for clinical AI.** Signed doses traced to source pages, checks that fail closed, test-first fixes, and a replay of stored answers before a safety change ships.
- **On-device AI.** Local model inference, retrieval over clinical guidelines, and speech in and out, on Apple silicon, Jetson and single-board computers.
- **Model training and evaluation.** LoRA fine-tuning and quantization of small models, judged by clinician review, with benchmark scores as advisory. [Research model card](https://huggingface.co/akaclinicalco/edgecdss-v3-research)
- **Resilient communications.** Starlink, Iridium, HF/VHF/UHF and WireGuard mesh for intermittent links.

## Stack

**Languages**

![Python](https://img.shields.io/badge/Python-30363D?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-30363D?style=flat-square&logo=gnubash&logoColor=white)

**On-device AI**

![llama.cpp](https://img.shields.io/badge/llama.cpp-30363D?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-30363D?style=flat-square&logo=ollama&logoColor=white)
![MLX](https://img.shields.io/badge/MLX-30363D?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-30363D?style=flat-square)

**Speech**

![Vosk](https://img.shields.io/badge/Vosk-30363D?style=flat-square)
![Piper](https://img.shields.io/badge/Piper-30363D?style=flat-square)

**Systems and networking**

![Ubuntu](https://img.shields.io/badge/Ubuntu-30363D?style=flat-square&logo=ubuntu&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-30363D?style=flat-square)
![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare_Tunnel-30363D?style=flat-square&logo=cloudflare&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-30363D?style=flat-square&logo=tailscale&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-30363D?style=flat-square&logo=wireguard&logoColor=white)

**Hardware**

![Apple silicon](https://img.shields.io/badge/Apple_silicon-30363D?style=flat-square&logo=apple&logoColor=white)
![Jetson Orin Nano](https://img.shields.io/badge/Jetson_Orin_Nano-30363D?style=flat-square&logo=nvidia&logoColor=white)
![Radxa Zero 3W](https://img.shields.io/badge/Radxa_Zero_3W-30363D?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-30363D?style=flat-square&logo=raspberrypi&logoColor=white)

## Background

Advanced Practice Paramedic (BS, NRP, FP-C, WP-C) with experience in critical care transport, special operations and clinical education.

MSc candidate in Austere Critical Care, College of Remote and Offshore Medicine Foundation. Thesis on artificial intelligence for diagnostic accuracy and clinical decision-making in austere medical environments.

Core committee member, Wilderness Medical Society AI Committee.
