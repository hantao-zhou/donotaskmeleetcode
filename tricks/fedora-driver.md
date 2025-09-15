To install the **latest compute-only NVIDIA driver** on Fedora (headless server use, no desktop GL/EGL/X11 stack), you follow the **“8.5.1 Compute-only System”** section of the instructions you pasted. Here’s the clean step-by-step procedure:

---

## 1. Preparation

Make sure kernel headers match your running kernel:

```bash
sudo dnf install kernel-devel-matched kernel-headers
```

---

## 2. Enable NVIDIA’s official CUDA repo (network method is easiest)

```bash
sudo dnf config-manager addrepo --from-repofile=https://developer.download.nvidia.com/compute/cuda/repos/fedora$(rpm -E %fedora)/x86_64/cuda-fedora$(rpm -E %fedora).repo
sudo dnf clean expire-cache
```

This ensures you always pull the latest packaged driver from NVIDIA.

---

## 3. Install Compute-only Driver

Choose **one** of the two kernel module branches:

* **Open Kernel Modules (preferred if supported on your GPU)**:

  ```bash
  sudo dnf install nvidia-driver-cuda kmod-nvidia-open-dkms
  ```

* **Proprietary Kernel Modules (fallback / broader GPU support)**:

  ```bash
  sudo dnf install nvidia-driver-cuda kmod-nvidia-latest-dkms
  ```

Both provide compute-only driver packages (no GL/EGL/Vulkan/X11).

---

## 4. Reboot

```bash
sudo reboot
```

---

## 5. Verify

After reboot:

```bash
nvidia-smi
```

You should see the driver version, GPU info, and that no X11 components are required.

---

✅ **Summary**:
On Fedora, for compute-only installation, the exact one-liner is:

```bash
sudo dnf install nvidia-driver-cuda kmod-nvidia-latest-dkms
```

(or replace `latest` with `open` if your GPU supports open kernel modules).

---

Do you want me to tailor this to **Fedora 42 specifically** (since you pasted that version), or should I make it more generic so it’ll stay valid when Fedora updates (e.g. Fedora 43+)?

After reboot, you should still run the fedora update to ensure every deprecated drivers are replaced with the correct version

PPS. it is crucial to ensure that your CPU support VGA output etc. and set the BIOS to IGFX