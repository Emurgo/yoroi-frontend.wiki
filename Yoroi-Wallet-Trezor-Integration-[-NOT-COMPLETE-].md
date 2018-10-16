## Reference

https://github.com/trezor/connect/tree/develop/src/js/webextension

https://github.com/trezor/connect

https://github.com/trezor/trezor-mcu

https://github.com/trezor/trezor-core

https://github.com/trezor/trezord-go

## Emulator Trezor One
OS : Ubuntu 16.04.5 Desktop http://releases.ubuntu.com/16.04/
1.  Install Git : https://git-scm.com/download/linux
2.  Install Docker : https://docs.docker.com/install/linux/docker-ce/ubuntu/
3.  Install udev rules : https://wallet.trezor.io/data/udev/trezor-udev_2_all.deb
4.  Install TREZOR Bridge : https://wallet.trezor.io/data/bridge/2.0.19/trezor-bridge_2.0.19_amd64.deb
5.  sudo systemctl edit --full trezord.service
6.  change "ExecStart=/usr/bin/trezord" to "ExecStart=/usr/bin/trezord -e 21324"
7.  systemctl restart trezord
8.  Clone : git clone https://github.com/trezor/trezor-mcu
9.  sudo apt-get install libsdl2-2.0-0
10. cd trezor-mcu
11. sudo ./build.sh EMU
12. sudo ./build/trezor-emulator-v[X.X...].elf
13. For Test: goto "https://trezor.io/start/" and select "Trezor One" then select "Continue to wallet"
