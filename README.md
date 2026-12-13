If you get this error when flash a firmware and reboot the esp32:

"Warning: XMC flash chip boot-up failure detected! Running XMC25QHxxC startup flow."

Searching some forum I found a solution: it works by adding these lines to the bootloader because the issue comes from that check causing the XMC flash startup error in bootloader_flash.c (around is_xmc_chip_strict / the XMC startup flow).

else if (mfid == 0x70) {
if (cpid >= 0x17 && cpid <= 0x20) {
matched = true;
}
}

I compiled the bootloader and share with you

You can:
- flash your fw
- go on: "https://espressif.github.io/esptool-js/"
- connect the esp32 with the boot button
- choose this bootloader
- select 0x0 address
- burn it
