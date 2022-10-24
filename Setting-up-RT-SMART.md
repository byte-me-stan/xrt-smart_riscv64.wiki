## Welcome to the xrt-smart_riscv64 wiki!

## Chapter 1: Setting up

### 1) How to install wsl (windows subsystem for Linux)

https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview

### 2) RT-Smart installation and compilation guide

https://github.com/Guozhanxin/rtthread-smart


replace arm with riscv64 or respective architecture.

### 3) Mount the file system

If the file system has not mounted as following, you can format the file system and reboot the qemu:


![image](https://user-images.githubusercontent.com/98496195/196486491-311b1d8b-30ea-4417-8886-68ba26fcd594.png)


msh /> mkfs virtio-blk0

### 4) To access user space application 

![image](https://user-images.githubusercontent.com/98496195/197479692-4669ea3c-31e4-40ac-83cd-c6f1549edabb.png)

![image](https://user-images.githubusercontent.com/98496195/197479881-873f7c4a-a78d-44f8-89c2-4ac4dac58838.png)
