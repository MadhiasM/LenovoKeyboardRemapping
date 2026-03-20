# What it does

Swaps Left Super and Left Alt key so they are handled correctly

# Prepare
Find the correct device:
```
cat /proc/bus/input/devices
```
It will return something like this with Vendor and Product ID:
```
I: Bus=0005 Vendor=17ef Product=619e Version=0001 
...
uhid/0005:17EF:619E.0008/input/input28 
```

# Adapt
```sh
sudo nano /etc/udev/hwdb.d/90-lenovo-external.hwdb
```
Adjust the Vendor (after 'v') and Product ID (after 'p') and swap the keys:
```
evdev:input:b0005v17EFp619E*
 KEYBOARD_KEY_700e2=leftmeta
 KEYBOARD_KEY_700e3=leftalt
```

700e2 is the physical left Alt key, which we swap with 700e3, the physical meta key.

# Reload
```
sudo systemd-hwdb update
sudo udevadm trigger
```

