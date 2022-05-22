# Usage

The files contained in this repository will not work on their own.  Unfortunately due to [Apple's EULA][1], we can't distribute the actual Vagrant `.box` file that this repository's code references.  You will have to build your own QEMU image for use with the open source `libvirt` & `qemu` tools.

Thanks to the [OSX-KVM][2] project, this has become much easier.

The steps to create an image for use with KVM, `libvirt` and QEMU are documented at the following link:

- [OSX-KVM: Requirements & Installation][3]

Once you have a working QCOW2 `.img` file, and `libvirt` VM (`.xml` definition for use with `virsh`), you are ready to [create a Vagrant Box as usual][4].

There is a helper script, [`package.sh`][5] in this repo which helps to run the same packaging command used to create the private LyraPhase-runner box.  To use this:

1. Optional: Edit the `Vagrantfile` and change any settings you may wish.
  - This `Vagrantfile` will be packaged as default settings for distribution inside the `.box` file.
  - For example, you may wish to:
    - Change the box name: `config.vm.box`
    - Change the hostname: `config.vm.hostname`
    - Change the NVRAM file path or name: `libvirt.nvram`
    - Assign more RAM: `libvirt.memory`
    - Change number of CPUs: `CPU_SOCKETS`, `CPU_CORES`, `CPU_THREADS` (Hint: Stick to a supported [well-known CPU topology for your Host][8])
  - It's not recommended to stray too far away from the default hardware configuration, unless you are experienced at using `libvirt` VM definitions for macOS
2. Edit `info.json`:
  - Replace `author` with your Vagrant Cloud or CI/CD username
3. Run `package.sh` and pass it your `.box` output filename:

       ./package.sh exampleuser-monterey-12-1-base.box

4. Use for any testing, [CI/CD][6] projects that need a MacOS VM!
  - Plain Vagrant Box:
    - Place a `Vagrantfile` that references your `.box` URL and/or name in your project's directory
    - Run `vagrant up` as usual
  - Test Kitchen:
    - [Install `vagrant-libvirt` dependencies][7]
    - Install `vagrant-libvirt` Vagrant plugin:

          vagrant plugin install vagrant-libvirt

    - Place a `.kitchen.libvirt.yml` in your cookbook's directory
    - Under `driver` settings, set: `driver: vagrant`, & `provider: libvirt`

          driver:
            name: vagrant
            provider: libvirt

    - Reference the `.box` URL and/or name for any per-host MacOS platforms under test:

          platforms:
            - name: macos-12.1
              lifecycle:
                pre_converge:
                - remote: sudo mkdir -p /tmp/kitchen
                - remote: sudo chown -R vagrant:vagrant /tmp/kitchen
              driver:
                box: exampleuser/monterey-12-1-base
                box_url: http://example-privatehost.local:8888/exampleuser-monterey-12-1-base.box
                communicator: ssh
                gui: true
                customize:
                  memory: 4096

[1]: https://github.com/LyraPhase/vagrant-macos-monterey-12-1-base/blob/master/LICENSE-macOSMonterey.pdf
[2]: https://github.com/kholia/OSX-KVM/
[3]: https://github.com/kholia/OSX-KVM/#requirements
[4]: https://www.vagrantup.com/docs/providers/virtualbox/boxes
[5]: https://github.com/LyraPhase/vagrant-macos-monterey-12-1-base/blob/master/package.sh
[6]: https://www.redhat.com/en/topics/devops/what-is-ci-cd
[7]: https://github.com/vagrant-libvirt/vagrant-libvirt#installation
[8]: https://web.archive.org/web/20220522003449/https://www.reddit.com/r/VFIO/comments/soua1b/questions_about_qemukvms_smp_parameter_and_cpu/