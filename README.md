# Ventoy - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://corporatedecoder.github.io/ventoy/)
## Introduction

Ventoy is a powerful and versatile open-source tool designed for creating bootable USB drives. It addresses the common challenge of users needing to install multiple operating systems or rescue tools from a single USB device without the hassle of repeatedly formatting and copying files. With Ventoy, users can simply copy ISO files onto the USB stick, boot from it, and select which ISO to use during startup.

The application supports a wide range of operating systems, including various versions of Windows and Linux distributions, making it a practical solution for IT professionals, system administrators, and casual users alike. Users can expect a straightforward installation process, seamless multi-boot capability, and the ability to easily update or modify ISO files without needing to reconfigure the USB drive.

Ventoy is particularly useful for users who frequently test different operating systems or need a multi-boot environment for system recovery. The ease with which you can manage ISO files and the ability to run multiple operating systems from a single USB stick significantly enhance productivity and simplify workflows in technical environments.

---

## System Requirements

| Requirement       | Details                                   |
|-------------------|-------------------------------------------|
| Operating System   | Windows 10 (64-bit) or Windows 11 (64-bit) |
| USB Drive          | At least 8 GB of available space           |

### Additional Considerations

- **USB Drive Type**: For optimal performance, it is recommended to use USB 3.0 drives, which offer faster read/write speeds compared to USB 2.0 drives. This will significantly reduce loading times for ISO files during boot.

- **File Format**: Ensure that the USB drive is formatted to FAT32 or exFAT. Ventoy will typically handle formatting during the installation process, but if you encounter issues, manually formatting the drive before installation may help.

- **USB Ports**: Some older computers may have compatibility issues with USB 3.0 ports. In such cases, using USB 2.0 ports may resolve detection issues during boot.

---

## Features

- **Multi-boot Support**: Ventoy allows you to boot multiple operating systems from a single USB drive. Simply add the desired ISO files to the USB, and Ventoy will handle the rest. This feature is particularly beneficial for users who need to test different environments or tools without juggling multiple USB sticks.

- **No Formatting Required**: Unlike traditional methods that require formatting the USB drive for each new ISO, Ventoy enables you to add or remove ISO files without reformatting. This not only saves time but also minimizes the risk of data loss.

- **Fast Boot Time**: Ventoy optimizes the boot process, allowing for quick access to your selected operating systems or tools. Users can expect a noticeable reduction in the time it takes to boot from USB compared to conventional methods.

- **Persistent Storage**: Users can create a persistent storage option for supported Linux distributions, enabling data retention across reboots. This means that any changes made during a session—such as installed software or saved files—can be preserved for future use.

- **UEFI and Legacy BIOS Support**: Ventoy supports both UEFI and Legacy BIOS, making it compatible with a wide range of computer systems. This dual support ensures that whether you are using a modern machine or an older one, you can boot effectively.

- **Easy ISO Management**: Adding new ISOs is as simple as dragging and dropping files onto the USB drive, making it user-friendly for all skill levels. There’s no need for complicated command-line operations or technical know-how.

- **Secure Boot Compatibility**: Ventoy supports Secure Boot, allowing users to boot with the latest security protocols enabled. This feature helps ensure that your boot environment is secure and protected from unauthorized access.

- **Customizable Boot Menu**: Users can customize the appearance and options of the boot menu, allowing for a personalized experience. You can change the background, text colors, and more, making it easier to identify different boot options at a glance.

- **Open Source**: As an open-source project, Ventoy allows users to view, modify, and contribute to the code, fostering a community-driven development environment. This openness encourages innovation and continuous improvement, ensuring that the tool evolves with user needs.

- **Regular Updates**: The development team frequently releases updates that enhance functionality and add support for new ISOs, ensuring users have access to the latest features. Staying updated improves compatibility and introduces new options that can enhance your booting experience.

---

## How It Works

1. **Download and Install**: Download the latest version of Ventoy for Windows from the official website and run the installer on your PC. The installation is straightforward and requires minimal configuration.

2. **Prepare USB Drive**: Connect your USB drive to your computer. Launch Ventoy, select the USB drive from the interface, and click the "Install" button to set it up for multi-boot. During this process, Ventoy will format the drive if necessary.

3. **Add ISO Files**: Once Ventoy is installed, simply copy your desired ISO files onto the USB drive. There’s no need for additional steps; just drag and drop the files. Ventoy supports a wide range of ISO formats, including those from various Linux distributions and Windows.

4. **Boot from USB**: Restart your computer and boot from the USB drive. You will see a menu where you can select which ISO to boot from. Use the arrow keys to navigate and the Enter key to select your desired operating system or tool.

### Example Scenario

Imagine you need to install both Windows 10 and a Linux distribution on a new machine. With Ventoy, you can prepare a single USB drive that contains both ISO files. After installing Ventoy, simply copy the Windows 10 ISO and your chosen Linux distro ISO onto the drive. When booting from the USB, you can select either option from the Ventoy menu, streamlining the entire installation process.

---

## Compatibility

**Operating Systems and Architecture**  
Ventoy is compatible with Windows 10 (64-bit) and Windows 11 (64-bit) operating systems. It also supports various Linux distributions, including Ubuntu, Fedora, Debian, and many others, as well as other OS installations that can be booted from an ISO file. This broad compatibility makes Ventoy a versatile tool for system administrators and tech enthusiasts.

**Hardware Requirements**  
The software requires a USB drive with a minimum capacity of 8 GB to accommodate the ISO files and associated functionality. While 8 GB is the minimum, using a larger USB drive (16 GB or more) is recommended to allow additional space for more ISO files and persistent storage if needed.

**Runtime Dependencies**  
Ventoy does not have any specific runtime dependencies beyond the operating system requirements mentioned above. It is a standalone application that does not require any additional software to function.

**Limitations and Notes**  
While Ventoy supports many ISO formats, not all ISO files may boot correctly. Users should ensure that the ISO files they are using are valid and properly configured for booting. Some custom or modified ISOs may not be compatible with Ventoy. It is advisable to test critical ISOs independently to verify their functionality before relying on them in a multi-boot setup.

---

## FAQ

### How do I install Ventoy on my USB drive?

To install Ventoy, download the latest version from the official site and run the installer. Select your USB drive in the Ventoy interface and click the "Install" button. This will prepare your USB drive for multi-boot use. Be sure to back up any important data on the USB drive, as the installation process will erase existing content.

### Can I use Ventoy to create a bootable USB for Windows?

Yes, Ventoy supports booting various Windows ISO files. Simply copy the Windows ISO to the USB drive after installation, and you'll be able to select it from the boot menu when you restart your computer. This makes it easy to install Windows on multiple machines with a single USB stick.

### Is it possible to update the ISO files on the USB drive?

Absolutely! One of the main advantages of Ventoy is that you can easily add, remove, or update ISO files on the USB drive without needing to format it. Just drag and drop the new ISO files onto the USB. This flexibility allows you to keep your USB drive up-to-date without needing to repeat the entire installation process.

### Does Ventoy support persistent storage for Linux distributions?

Yes, Ventoy allows for the creation of persistent storage for supported Linux distributions, enabling you to save changes and files across reboots. This is particularly useful for testing and using live environments where you want to retain configurations, installed software, or user data.

### What should I do if my USB drive is not recognized during boot?

If your USB drive is not recognized during boot, ensure that your BIOS or UEFI settings are configured to boot from USB. Additionally, check that the USB drive is properly formatted and that Ventoy was installed correctly. If the issue persists, try using a different USB port or another USB drive to rule out hardware problems. Sometimes, updating the firmware of your motherboard can also resolve boot issues.

---

## Disclaimer

Details about software functionality and compatibility may vary by version and system configuration. It is advisable to back up important data before making any changes to your system or using USB drives for booting. Users should also be aware that while Ventoy aims for broad compatibility, certain ISOs may have specific requirements that must be met to boot successfully.

---

## License

The licensing terms for Ventoy are not specified in the available documentation. Users should consult the license distributed with the software or refer to the official Ventoy website for more information regarding licensing terms. As an open-source project, contributions and modifications are welcome, allowing the community to participate in its ongoing development and improvement.
