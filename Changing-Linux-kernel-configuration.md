## (Re)configuring linux kernel ##

1. cd into .../panog2_linux/litex-buildenv/third_party/buildroot
2. make BR2_EXTERNAL=.../panog2_linux/litex-buildenv/third_party/linux-on-litex-vexriscv/buildroot/ linux-menuconfig
3. The updated config is saved in .../panog2_linux/litex-buildenv/third_party/buildroot/output/build/linux-5.0.13/.config
4. run "make"
5. After everything is rebuilt, .../litex-buildenv/third_party/buildroot/output/images/Image is the updated kernel.
6. cd into .../panog2_linux/litex-buildenv
7. run "make third_party/buildroot/output/images/Image.fbi"
8. run "cp third_party/buildroot/output/images/Image.fbi ../prebuilt"
9. cd into .../panog2_linux
10. Run "make flash_kernel" to update the kernel.
