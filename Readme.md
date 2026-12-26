# Compile
```bash
git clone https://github.com/Paulicat/steamdeck-dkms.git
sudo tar xzf 'steamdeck-dkms-6.8.12-valve2+2.tar.gz' -C /usr/src
sudo dkms install 'steamdeck/6.8.12-valve2+2'
sudo modprobe -a steamdeck steamdeck_hwmon steamdeck_leds steamdeck_extcon
dkms status
```
