# t2-egpu-nvidia-a1989

**NVIDIA eGPU enablement on Apple T2 Intel Macs under Linux — Resizable BAR windowing method**

Forked from [TelescaAntonio/t2-egpu-nvidia](https://github.com/TelescaAntonio/t2-egpu-nvidia).

This fork is to document successful hardware validation on a 2018 13-inch Macbook Pro (A1989, MacbookPro 15,2). The original procedure was reproduced on CachyOS with two GPUs, tested separately:
- NVIDIA RTX 3060 Ti
- NVIDIA Quadro RTX 5000

I found the original repo when trying to turn an old mac I was not using into a homelab to run local LLMs using second hand GPUs. Initially tried doing it on T2 Mint, but could not get the eGPUs to work reliably. After finding the original repo and following the installation procedure on CachyOS, I was able to get it working. 

**FOLLOW THE INSTALLATION STEPS EXACTLY.** In particular, the NVIDIA driver must not bind before PCIe BAR remediation, and GSP firmware must remain disabled.

Future plans include testing multiple GPUs simultaneously, but I need some extra hardware first.

---

## TL;DR

T2-equipped Intel Macs hard-hang (no panic, no log) when a Thunderbolt eGPU's BARs are accessed above the 4 GiB boundary — **even when firmware declares a 64-bit window** — and, independently, when the NVIDIA GSP firmware boots. This is a long-standing limitation on several T2 machines, unresolved upstream ([t2linux issue #189](https://github.com/t2linux/T2-Debian-and-Ubuntu-Kernel/issues/189)). Note: some T2 models/topologies work with `pci=realloc` alone — this method targets the machines where that is not enough (like the MacBookPro16,1).

**The fix (software-only):**
1. Shrink BAR1 (VRAM aperture) to 64 MiB via PCIe **Resizable BAR** (`setpci`)
2. PCI subtree **remove + rescan** → all BARs land in the firmware's 32-bit prefetchable window
3. Bind the **proprietary** NVIDIA driver (580.xx branch) with `NVreg_EnableGpuFirmware=0 NVreg_EnableMSI=0`

Validated: MacBookPro15,2 (A1989)
- RTX 3060 Ti (8 GiB), Ollama inference with Llama 3.2 3B
- Quadro RTX 5000 (16 GiB), Ollama inference with Gemma 4 12B

## ⚠️ Read before you try

- On my configuration, **the displays stop working once Linux boots** when the eGPU is connected and powered on before startup, neither the Mac's internal display nor external monitors work after Linux fully boots (works on Limine, but not afterwards). The system continues running and is accessible through SSH. No idea why it does that ¯\\\_(ツ)\_/¯
- A wrong step (driver bound before BAR remediation, GSP enabled, BAR left above 4 GiB) **hard-hangs the machine instantly** with no log. The script fails closed at every guard — do not remove the guards.
- PCI addresses (`45:00.0`, bridge `06:00.0`, root port `00:01.1`, window base `c1700000`) are **specific to this machine/topology**. Identify yours with `lspci -tv` and `lspci -vv -s 00:0x.y | grep Prefetchable` and update the script before running.
- `nvidia-open` / GSP-only driver branches will **never** work on this platform (GSP boot kills the T2 fabric). Stay on a proprietary branch supporting `NVreg_EnableGpuFirmware=0` (validated: 580.173.02).

## Contents

| Path | Description |
|---|---|
| `scripts/egpu-attach.sh` | Boot-time attach script (guards + ReBAR shrink + rescan + controlled bind) |
| `config/nvidia-egpu.conf` | modprobe options + blacklist (`/etc/modprobe.d/`) |
| `config/egpu.service` | systemd oneshot unit (`/etc/systemd/system/`) |
| `docs/INSTALL.md` | Step-by-step installation guide |
| `docs/verification-report.txt` | Full validation evidence: nvidia-smi -q, lspci -vv, dmesg, load telemetry |
| `paper/` | Preprint (PDF on release) |

## Quick start

See [docs/INSTALL.md](docs/INSTALL.md). Summary:

```bash
# 1. Packages (CachyOS/Arch, legacy 580xx branch)
sudo pacman -S nvidia-580xx-dkms nvidia-580xx-utils opencl-nvidia-580xx bolt

# 2. Kernel cmdline: add intel_iommu=on, reboot

# 3. Authorize the enclosure (once)
boltctl list && sudo boltctl enroll --policy auto <UUID>

# 4. Install the three files (adjust PCI addresses first!)
sudo cp config/nvidia-egpu.conf /etc/modprobe.d/
sudo cp config/egpu.service /etc/systemd/system/
sudo install -m 755 scripts/egpu-attach.sh /usr/local/sbin/
sudo systemctl daemon-reload && sudo systemctl enable egpu.service
sudo mkinitcpio -P   # blacklist must reach early boot
sudo reboot
```

Verify: `systemctl status egpu.service`, `nvidia-smi`, and `lspci -vs <GPU> | grep 'Memory at'` → **all addresses must be < 0x100000000**.

## Validated configuration

- MacBookPro15,2 (Intel i5-8259U, Apple T2), CachyOS Linux, kernel 7.3.9-1-cachyos, Limine, btrfs
- GOLDSOUN Thunderbolt 3/4 eGPU Dock (Intel JHL7440 Titan Ridge DD, with JHL7540 Titan Ridge 4C upstream), connected via  Thunderbolt 3 interface.
- NVIDIA Quadro RTX 5000 (TU104GL, 16GiB VRAM, VBIOS 90.04.36.00.01)
- NVIDIA GeForce RTX 3060 Ti (GA104, 8GiB VRAM, VBIOS tbd)
- nvidia-580xx-dkms 580.196.11, CUDA 13.0, bolt 0.9.11

## Citation

```bibtex
@misc{telesca2026t2egpu,
  author = {Telesca, Antonio},
  title  = {Circumventing Apple T2 Thunderbolt MMIO Restrictions: Enabling
            Large-BAR NVIDIA GPUs on Intel Macs via Resizable BAR Windowing},
  year   = {2026},
  publisher = {Zenodo},
  doi    = {10.5281/zenodo.22011607}
}
```

## License

**GNU AGPL-3.0** — see [LICENSE](LICENSE).

- You may use, study, modify and redistribute this software, but **any derivative — including software offered as a network service — must remain open source under the same license**, retaining the copyright notice of Antonio Telesca / IRST Institute. See [NOTICE](NOTICE) for details.
- **Citation**: if you use this software in academic work, please cite the paper — A. Telesca, *"Circumventing Apple T2 Thunderbolt MMIO Restrictions"*, 2026, DOI [10.5281/zenodo.22011607](https://doi.org/10.5281/zenodo.22011607) (machine-readable form in [CITATION.cff](CITATION.cff)).
- **Commercial / closed-source licensing** is available separately: contact antonio.telesca@irst-institute.eu.
