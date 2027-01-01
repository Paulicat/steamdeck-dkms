# Compile
```bash
git clone https://github.com/Paulicat/steamdeck-dkms.git
sudo mv steamdeck-dkms -C /usr/src
sudo dkms install 'steamdeck-dkms'
sudo modprobe -a steamdeck steamdeck_hwmon steamdeck_leds steamdeck_extcon
dkms status
```
