## Welcome to the xrt-smart_riscv64 wiki!

## Chapter 1: Setting up

Setting up the RT-Smart micro-kernel on QEMU virtual rscv64 architecture is simple and straight forward using WSL 2 (Windows Subsystem for Linux). This tutorial is done on Microsoft Windows 11 Home (Processor 11th Gen Intel(R) Core(TM) 2.8GHz with 12GB RAM. RT-SMART uses RT-Thread as a subsystm.

Also do take note that there is no IDE available for RT-SMART for now.

### 1) How to install wsl (windows subsystem for Linux)

In order to install the Windows Subsystem for Linux, follow the tutorial from here [Link](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview)

### 2) RT-Smart installation and compilation guide

#### git checkout 

https://github.com/Guozhanxin/rtthread-smart

#### To set the environment 
#source smart-env.bat riscv64 

#### To download the respective tool chain change working directory to rtthread-smart/tools
#python3 get_toolchains.py riscv64

#### Update the sub-module

#git submodule init
#git submodule update

#### After the submodule is updated, it needs to switch to the rt-smart branch:

#cd kernel
#git checkout rt-smart

#### And update kernel's rt-smart branch to the latest version

#git pull origin rt-smart

Reference : RT-Smart Compilation Instructions [Link](https://github.com/Guozhanxin/rtthread-smart).
            replace arm with riscv64 or respective architecture.

#### If you are getting an error with get_toolchain.py as following, 

![image](https://user-images.githubusercontent.com/98496195/201149151-9e70b412-a5ca-404f-80f8-8e44e6671002.png)

download it manually using the below command
#wget http://117.143.63.254:9012/www/rt-smart/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu_latest.tar.bz2

and untar to rtthread-smart/tools/gnu_gcc directory.

### 3) Mount the file system

If the file system has not mounted as following, you can format the file system and reboot the qemu:

![image](https://user-images.githubusercontent.com/98496195/196486491-311b1d8b-30ea-4417-8886-68ba26fcd594.png)

msh /> mkfs virtio-blk0

### 4) To access user space application 

![image](https://user-images.githubusercontent.com/98496195/197479692-4669ea3c-31e4-40ac-83cd-c6f1549edabb.png)

![image](https://user-images.githubusercontent.com/98496195/197479881-873f7c4a-a78d-44f8-89c2-4ac4dac58838.png)


### 5) Disk full error

![image](https://user-images.githubusercontent.com/98496195/200987409-7f4cc936-8330-4f02-b5cc-8d072ffac0d1.png)

65536k SD card may be too small for you. You can try to increase the size of the SD card,like this 

dd if=/dev/zero of=sdroot.bin bs=1M count=12

then rename the sdroot.bin to sd.bin and copy to the destination folder /kernel/bsp/quem-virtu-riscv/

### 6) Error: unrecognized opcode `fence.i`, extension `zifencei` required while compiling rtthread.elf

Found similar bug here https://www.mail-archive.com/bug-binutils@gnu.org/msg39789.html

![image](https://user-images.githubusercontent.com/98496195/201574179-bc2493ab-0fa5-4e82-a8de-d32dbf618cf7.png)

 fix it by appending zifencei in your -march in /kernel/bsp/qemu-virt64-riscv/rtconfig.py which looks like this:|

        DEVICE  = ' -mcmodel=medany -march=rv64imafdcv_zifencei -mabi=lp64d'

Well, every time compiler asks you what is required, you can fix this type of error by appending that character to -march= in the end. But I suppose you should disable FPU support by using scons --menuconfig.

### 7) Error: Failed to merge target specific data of file /root/rtthread-smart-tool

![image](https://user-images.githubusercontent.com/98496195/202118444-17f17339-8a78-4757-878a-b67d132ea4c9.png)

Disable the FPU  by running scons --menuconfig under bsp/qemu-virt64-riscv

![image](https://user-images.githubusercontent.com/98496195/202118477-96189e21-1804-4083-a14e-b116712a31ee.png)

then modify the compilation script rtconfig.py as below;

#riscv64-unknown-linux-musl-gcc -v

take note of the -march and -mabi to reflect exactly same in rtconfig.py compilations file.
(RISCV Compiler Reference - https://www.sifive.com/blog/all-aboard-part-1-compiler-args)

Reference : https://gitee.com/rtthread/rt-thread/blob/rt-smart/bsp/qemu-virt64-riscv/README.md

It will be helpful to have a basic idea of what RISC-V ISA is though. What we are doing here with those characters is telling the compiler what ISA we are using.

![image](https://user-images.githubusercontent.com/98496195/202120016-1318abbd-7a8d-47fc-a415-fd6007036ae4.png)


RISC-V ISA Modular - https://www.youtube.com/watch?v=bUF7_hCqLcc
RISC-V Core Platform - https://www.youtube.com/watch?v=170bnICTnLA
RISC-V An Introduction to RISCV Architecture - https://www.youtube.com/watch?v=m8DqCTogb8w&t=584s
### 8) userapps scons compilation error

![image](https://user-images.githubusercontent.com/98496195/202142690-0009b089-f0e4-419b-8e49-510c4112f5b3.png)

The library (the librtthread.a you are linking) we deployed is for soft-float (no 'd') and you should use the toolchain without double float support. Maybe you can try to run gettoolchain.py again. 
It's possible to distinguish if an elf file is soft-float or not; by inspecting its header with any ELF tool you like. You will see a flag in its header indicating its property.

![image](https://user-images.githubusercontent.com/98496195/202143061-455dc579-822e-4a3c-b09e-194e35da0057.png)

