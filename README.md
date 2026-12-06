# comm-improve-compatibility

Compatibility and general improvements package for Manjaro-based distributions, providing custom hooks and optimized configurations for better system integration.

## 📋 Description

The `comm-improve-compatibility` is a utility package that brings together various hooks, scripts, and configurations to improve system compatibility and overall functionality. This package centralizes adjustments that would be too specific to be distributed in separate packages but are important for the overall user experience.

## 🔧 Features

- Custom hooks for system integration
- USB sticks and external disks keep working after a kernel upgrade, until the reboot (`kernel-modules-hook`)
- The GRUB boot loader on disk is reinstalled whenever the `grub` package is upgraded (`install-grub`), and once on systems that upgraded it before
- `comm-auto-pstate.service` switches Intel CPUs without HWP, and Ice Lake and Tiger Lake, to the `passive` pstate mode at boot unless the kernel command line sets one; every other Intel and every AMD CPU gets the `active` mode
- Once, the `intel_pstate`, `amd_pstate` and `cpuidle.governor=teo` parameters older ISOs wrote into the kernel command line are removed, so the mode above applies; the previous `/etc/default/grub` is kept as `grub.before-pstate-cleanup`
- Optimization and compatibility scripts
- Optimized default configurations
- System adjustments for better performance
- Integrations between different system components

## 📦 Installation

```bash

# Or via package manager
pamac install comm-improve-compatibility
```

## ✅ Checks

```bash
python3 -m unittest discover -s tests
```

`systemd-exposure.json` records the `systemd-analyze security` score of each system service, so a change that raises it stands out in review.

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ✨ Acknowledgments

- Inspired by the biglinux-improve-compatibility package from BigLinux
- Community of developers and users who contribute to the project
