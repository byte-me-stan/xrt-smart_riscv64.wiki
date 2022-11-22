App to port over
https://www.rt-thread.org/document/site/#/rt-thread-version/rt-thread-smart/application-note/app-list/app-list

Tutorial reference link
https://www-rt--thread-org.translate.goog/document/site/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp#/rt-thread-version/rt-thread-smart/application-note/port-app/port-app

RT-Smart tool chain released
http://office.rt-thread.com:9012/www/rt-smart/


Reference for toolchain

https://mindchasers.com/dev/rv-getting-started

Riscv-collab

[riscv-collab](https://github.com/riscv-collab/riscv-gnu-toolchain) is the upstream that most risc-v toolchains derived from. However, for an OS with user space support, it requires a specific toolchain with stuff like build-in header etc. Hence, it's impossible to build an app runs in RT-Smart environment with a Linux toolchain.

