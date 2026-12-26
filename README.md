<br/>
<div align="center">
  <h3 align="center">Hardware Sniffer</h3>

  <p align="center">
    It's a crucial component of the <a href="https://github.com/lzhoang2801/OpCore-Simplify">OpCore Simplify</a> project, it plays an essential role in simplifying and automating the process of collecting and analyzing hardware data. The name emphasizes its function of "sniffing out" all relevant hardware details to provide a comprehensive overview of the system's components.
    <br />
    <br />
    <a href="#-features">Features</a> •
    <a href="#-qa">Q&A</a> •
    <a href="#-how-to-use">How To Use</a> •
    <a href="#-contributing">Contributing</a> •
    <a href="#-license">License</a> •
    <a href="#-credits">Credits</a> •
    <a href="#-contact">Contact</a>
  </p>
</div>

> [!NOTE]
> This project is signed to ensure security and trustworthiness.

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#-features">Features</a></li>
    <li><a href="#-qa">Q&A</a></li>
    <li><a href="#-how-to-use">How To Use</a></li>
    <li><a href="#-contributing">Contributing</a></li>
    <li><a href="#-license">License</a></li>
    <li><a href="#-credits">Credits</a></li>
    <li><a href="#-contact">Contact</a></li>
  </ol>
</details>

---

## ✨ **Features**

- **Comprehensive Hardware Collection**: 
  - Extracts information about your motherboard, CPU, GPU, monitor, network adapters, audio devices, USB controllers, input devices, storage controllers, biometric sensors, Bluetooth, SD controllers, and system devices using the WMI command-line (WMIC) utility.
  
- **Innovative Detection Techniques**:
  - 📌 **Motherboard Chipset Identification**: Uses PCI Device details for accurate Intel chipset recognition.
  - 📌 **CPU Codename Recognition**: Identifies the CPU codename through "Family x Model x Stepping x" without querying Intel ARK or AMD websites.
  - 📌 **GPU Codename Recognition**: Determines the GPU codename using the device ID.
  - 📌 **Input Device Connection Type**: Identifies input devices (e.g., touchpad, touchscreen) connection type (i2c, PS2, SMBus, USB).

## ❓ **Q&A**

- **Support for macOS and Linux?**
  - **macOS**: ❌ No. Due to potential inaccuracies caused by Hackintosh modifications, we cannot guarantee accurate information.
  - **Linux**: 🔄 Work in progress in branch [add-linux-support](https://github.com/lzhoang2801/Hardware-Sniffer/tree/add-linux-support)

## 🚀 **How To Use**

1. **Download**: Head to the [Releases](https://github.com/lzhoang2801/Hardware-Sniffer/releases) tab of Hardware Sniffer and download the latest version.
   
   ![Releases Tab](https://i.imgur.com/gAoVphx.png)

2. **Launch**: Run `Hardware-Sniffer.exe`. The information gathering process might take a few moments.

   ![Hardware Information Collection](https://i.imgur.com/aDB0Wsb.png)

3. **Main Menu**: Once data collection is complete, you’ll reach the main screen with three options:

   - **T. Toggle Hardware Report View**: Switch between Short / Full view modes
   - **H. Export Hardware Report**: Save the report in JSON format
   - **A. Dump ACPI Tables**: Collect and save ACPI tables

   ![Hardware Sniffer Main](https://i.imgur.com/P0lP9pI.png)

4. **Use with OpCore Simplify**: Select the two options in order: `Export hardware report` and `Dump ACPI Tables`.
5. **Results**: Your output will be saved in the `Results` folder in the program's directory.

   ![Results](https://i.imgur.com/gxV4aLL.png)

## 🤝 **Contributing**

Contributions are **highly appreciated**! If you have ideas to improve this project, feel free to fork the repo and create a pull request, or open an issue with the "enhancement" tag.

Don't forget to ⭐ star the project! Thank you for your support! 🌟

## 📜 **License**

Distributed under the BSD 3-Clause License. See `LICENSE` for more information.

## 🙌 **Credits**

- **WMI**: [Microsoft WMIC Utility](https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmic) and [Python WMI Module](https://github.com/tjguk/wmi) by tjguk
- **cpuid.py**: [flababah/cpuid.py](https://github.com/flababah/cpuid.py) - A pure Python library for accessing x86 processor details
- **pci.ids**: [The PCI ID Repository](https://pci-ids.ucw.cz/)
- **usb.ids**: [The USB ID Repository](http://www.linux-usb.org/usb.ids)
- **run.py**: By [CorpNewt](https://github.com/corpnewt) - Manages executing system commands through the `subprocess` module

## 📞 **Contact**

**Hoang Hong Quan**
> Facebook [@macforce2601](https://facebook.com/macforce2601) &nbsp;&middot;&nbsp;
> Telegram [@lzhoang2601](https://t.me/lzhoang2601) &nbsp;&middot;&nbsp;
> Email: lzhoang2601@gmail.com

## 🌟 **Star History**

[![Star History Chart](https://star-history.dera.page/svg?repos=lzhoang2801/Hardware-Sniffer&type=Date)](https://star-history.dera.page/#lzhoang2801/Hardware-Sniffer&Date)


### Alpine Linux collection

Boot the target computer directly in UEFI mode using Alpine Linux, with sysfs mounted. Install `python3`, `pciutils` and `usbutils` from the repositories configured for that Alpine release. No Windows `wmi` package or `sudo` command is required. Run the collector as root so firmware tables and device attributes can be read:

```sh
apk add python3 pciutils usbutils
python3 Hardware-Sniffer-CLI.py --export --output-dir /path/to/writable/SysReport
```

Transfer `SysReport/Report.json` and the complete `SysReport/ACPI/` directory together. In OpCore-Simplify, select the JSON report and then select the ACPI directory. For the bootable Alpine USB workflow, use the matching [OpCore-Simplify changes](https://github.com/lzhoang2801/OpCore-Simplify/pull/772), which integrate report selection and accept unknown Secure Boot and chassis type. Exit status 3 indicates a collection failure, 4 a report write failure, and 5 an ACPI dump failure. A missing or invalid DSDT fails the dump; an earlier ACPI directory is retained if staging fails.

The collector does not assume that an unreadable Secure Boot variable is disabled. A missing ACPI PCI root UID causes the PCI path to be omitted, not guessed. GPU and network PCI enumeration also works without loaded display or network drivers, but monitor, audio, Bluetooth and other details may depend on kernel drivers. Missing devices or paths can affect EFI generation; inspect the result on the target machine. Boot media, BIOS settings, kernel configuration and dynamic ACPI tables may affect the captured data. The standard Linux sysfs dump copies tables from the top-level table directory. A virtual machine or container describes its own environment and is not a substitute for a bare-metal dump.
