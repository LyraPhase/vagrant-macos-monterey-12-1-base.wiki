# Vagrant Box Terms of Use

This Vagrant box is built with macOS 12.1. By using this vagrant box, you are agreeing to the [software license agreement for macOS](https://www.apple.com/legal/sla/).  Apple's license agreement allows you to run macOS on Apple hardware.  You are limited to a maximum of two VMs running macOS per-system.  Prior to using the Apple Software, the End User Lessee must review and agree to be bound by the terms applicable to any software preinstalled on the Apple Software, including, but not limited to Apple’s Xcode developer software and any other Apple or third-party software.

## When using with Chef Software

This box is intended solely for Your personal, non-Commercial Purposes, or Experimental Use under the [Chef Software license agreement](https://www.chef.io/end-user-license-agreement/).

# Is this Legal?

Obligatory disclaimer: I am not a lawyer, and this is not legal advice!

This question has been addressed by many others already.  In short: yes it's legal, so long as you follow the software license terms.

All code and files contained in this repository _**do not**_ include any Apple Software whatsoever.  These are just metadata and files used to describe a virtual machine using Vagrant.  You are expected to build your own Vagrant box image which contains the Apple Software, as distributed by Apple Inc.

Further discussion on this topic can be found at the following sources:

- [OSX-KVM: Is This Legal?][legal-1]
- [Gabriel Somlo's Post on the legal aspects involved when running macOS under QEMU/KVM][legal-2]
- [Sick.Codes Blog: Is Hackintosh OSX KVM or Docker OSX Legal?][legal-3]
- [OpenCore Docs: Legality of Hackintoshing][legal-4]

## How was this developed? Was any reverse engineering done?

**TLDR;** No! There was no reverse engineering done, nor was it necessary. Period.

Portions of this repository's software were translated and adapted from QEMU & KVM virtual machine definitions, as well as various `libvirt` XML templates for MacOS that can be found freely available online and distributed under Free and Open Source Software projects.  Additional sources of knowledge used for developing this Vagrant Box were all Free and Open Source Software projects.  No reverse engineering was necessary thanks to the free and open sharing of the Open Source Community.  These projects and sources include:

- [OSX-KVM][3]
- [Docker-OSX][4]
- [KhronoKernel OpenCore VM Images][5]
- [OpenCore][6]
- [Asahi Linux Docs][7]
- [QEMU Wiki][8]
- [Libvirt Wiki][9]
- [TianoCore OVMF Build Docs][10]
- [Using UEFI in QEMU/KVM (AArch64 + AArch32)][11]
- [TianoCore EDK2][12]
- [vagrant-libvirt QEMU Customization][13]
- [How to emulate block devices with QEMU][14]

[legal-1]: https://github.com/kholia/OSX-KVM#is-this-legal
[legal-2]: https://www.contrib.andrew.cmu.edu/~somlo/OSXKVM/#sec_4
[legal-3]: https://sick.codes/is-hackintosh-osx-kvm-or-docker-osx-legal/
[legal-4]: https://dortania.github.io/OpenCore-Install-Guide/why-oc.html#common-myths

[1]: https://www.contrib.andrew.cmu.edu/~somlo/OSXKVM/#sec_4
[2]: https://github.com/kholia/OSX-KVM#is-this-legal
[3]: https://github.com/kholia/OSX-KVM
[4]: https://github.com/sickcodes/Docker-OSX
[5]: https://github.com/khronokernel/khronokernel.github.io/blob/master/Binaries/OpenCore/README.md
[6]: https://github.com/acidanthera/OpenCorePkg
[7]: https://github.com/AsahiLinux/docs/wiki/Open-OS-Ecosystem-on-Apple-Silicon-Macs
[8]: https://wiki.qemu.org/Documentation/Platforms/ARM
[9]: https://wiki.libvirt.org/page/QEMUSwitchToLibvirt
[10]: https://github.com/tianocore/tianocore.github.io/wiki/How-to-build-OVMF
[11]: https://web.archive.org/web/20190331000332/https://wiki.linaro.org/LEG/UEFIforQEMU#Using_persistent_UEFI_variables
[12]: https://github.com/tianocore/edk2
[13]: https://gist.github.com/mcastelino/d7477dd6183244c5fe64c17c9b4c2c88
[14]: https://blogs.oracle.com/linux/post/how-to-emulate-block-devices-with-qemu