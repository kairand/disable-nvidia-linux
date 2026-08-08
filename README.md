# Disable Nvidia on Linux

- Written by: KairanD.
- Version: 1.2.0.
- Date: 2026/08/08.
- License: CC BY-SA 4.0. You may share and adapt the content with attribution, and derivative works must be released under the same license.

This is a very simplied Linux guide showing how to disable an Nvidia dedicated graphics card on a laptop. Available for Arch Linux (and derivatives) and Debian and Ubuntu (and derivatives).

### Additional credits

Bayasdev's nvidia-gpu-off guide: https://github.com/bayasdev/nvidia-gpu-off

## Description

Problems with Nvidia drivers are unfortunately common on Linux. If you have an old laptop with a dedicated Nvidia graphics chip, you may notice high energy consumption and overheating. Currently, only Turing or newer GPUs are supported by Nvidia, and trying to install old proprietary drivers on systems with recent kernels is increasingly difficult. On the other hand, the Nouveau open source graphics driver is generally unable to properly control the GPU power.

This guide is specially useful for laptops with Kepler (GT and GTX 700 series) or older GPUs, which are very problematic and are compatible only with very outdated proprietary drivers. However, it may also help if your computer has a Maxwell (GT and GTX 800 series) or Pascal (GT or GTX 1000 series) graphics chip, since the official support has ended recently.

If you follow this guide, your Nvidia graphics chip will be permanently turned off, unless you undo the changes. As a result, if your computer has video outputs (VGA, HDMI, Display Port, etc.) connected directly to the Nvidia GPU, they will stop working.

## Alternative

If you have an older laptop (such as my Asus S46CB, that has a GT 740M), bumblebee (with bbwitch) may still be the most practical way to turn the card off. To try it, for Arch Linux (and derivatives):
```
sudo pacman -S bumblebee primus bbswitch-dkms linux-headers linux-lts-headers
```
Then add your user to the bumblebee group:
```
sudo gpasswd -a $USER bumblebee
```
Enable the service and reboot your system:
```
sudo systemctl enable bumblebeed.service
```
For Debian:
```
sudo apt install bumblebee primus linux-headers-amd64
```
Bumblebee is generally not a good option for modern laptops.

## Guide

Follow these instructions with caution. Do not try to rush.

### 1. Remove Nvidia drivers and their dependencies

For Arch Linux (and derivatives):
```
sudo pacman -Rns $(pacman -Qsq 'nvidia')
```
For Debian, Ubuntu (and derivatives):
```
sudo apt autoremove --purge *nvidia*
```
Reboot your computer.

### 2. Discover PCI busses

Run the command below and identify the numerical busses related to the Nvidia GPU:
```
lspci | grep NVIDIA
```
For example, 01:00.0 identifies the graphics chip and 01:00.1 identifies the graphic chip's audio interface on my laptop.

### 3. Install the ACPI call script

For Arch Linux (and derivatives):
```
sudo pacman -S acpi_call-dkms linux-headers linux-lts-headers
```
For Debian, Ubuntu (and derivatives):
```
sudo apt install acpi-call-dkms linux-headers-amd64
```
After installing, let's load the kernel module:
```
sudo modprobe acpi_call
```

### 4. Discover the correct ACPI call

For Arch Linux (and derivatives):
```
sudo /usr/share/acpi_call/examples/turn_off_gpu.sh
```
For Debian, Ubuntu (and derivatives):
```
sudo /usr/share/doc/acpi-call-dkms/examples/turn_off_gpu.sh
```
A text output will be generated. Find the line that has the expression "works!" and copy the address, beginning with `\_`. For my laptop, it was `\_SB.PCI0.PEG0.PEGP._OFF`.

### 5. Blacklist nouveau

Now, let's blacklist the Nouveau open source driver to prevent loading at system boot:
```
echo 'blacklist nouveau' | sudo tee -a /etc/modprobe.d/blacklist.conf
```

### 6. Load ACPI call

Now, to load ACPI call when the system boots:
```
echo 'acpi_call' | sudo tee -a /etc/modules-load.d/acpi_call.conf
```

### 7. Turn off GPU

To disable the dedicated GPU at boot, do:
```
echo 'w /proc/acpi/call - - - - \\_SB.PCI0.PEG0.PEGP._OFF' | sudo tee -a /etc/tmpfiles.d/acpi_call.conf
```
Replace `\_SB.PCI0.PEG0.PEGP._OFF` by the expression you found on item 4.

### 8. Remove GPU busses

The following commands are related to the GPU busses you found on item 2. Please replace and run for each, as shown below:
```
echo 'w /sys/bus/pci/devices/0000:01:00.0/remove - - - - 1' | sudo tee -a /etc/tmpfiles.d/remove_gpu_from_lspci.conf
```
```
echo 'w /sys/bus/pci/devices/0000:01:00.1/remove - - - - 1' | sudo tee -a /etc/tmpfiles.d/remove_gpu_from_lspci.conf
```

### 9. Rebuild initramfs

For Arch Linux (and derivatives):
```
sudo mkinitcpio -P
```
For Debian, Ubuntu (and derivatives):
```
sudo update-initramfs -u -k all
```

Now reboot your system and check if power consumption and heat generation have reduced.