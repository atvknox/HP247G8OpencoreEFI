# HP247G8 -- hackintosh EFI

A fairly functional OpenCore Ryzentosh EFI for the HP 247 G8, featuring an AMD Ryzen 5 3500U (Picasso, Zen+), Radeon Vega 8 iGPU and 8GB DDR4 RAM.
Uses NootedRed and successfully boots macOS 15 (Sequoia).

1. Suspend / resume, graphics acceleration, battery indicator, media keys, audio and brightness work.
2. Wi-Fi and Bluetooth don't. A sarcastic thanks to Realtek.
3. Networking/Internet? USB Tethering with HoRNDIS. iOS device(s) should work w/o this kext, else...
4. Feel free to discover the remaining limitations and advantages yourself.
5. Generate your own SMBIOS identifiers (`Serial`, `UUID`, `MLB`, `ROM`) before using this EFI.
6. Follow the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)

On a side note: After installation, if it gets stuck on the apple logo: force shutdown the system and disable NootedRed and try booting again. If it boots, open a terminal and run: 
- `sudo defaults write /Library/Preferences/com.apple.coremedia allowMetalTransferSession -bool NO`
- `sudo chmod 644 /Library/Preferences/com.apple.coremedia.plist`

and reboot with NootedRed enabled. 

These configurations may or may NOT work for you, even if you have the exact same device and model. I shall NOT be responsible for any kind of issues or damages.
