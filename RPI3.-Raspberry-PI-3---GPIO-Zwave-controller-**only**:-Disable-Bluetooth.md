> This topic is ONLy important if you have a Raspberry **3 AND** a GPIO ZWave controller like razberry/razberr2
> I repeat, this does not to be done on a RPI < 3 or with a USB controller Z-Wave!

# TLTD:
Generally, due to the way the UART ports work, we need to use the UART Port 0, since that one is not coupled to the CPU clock or the load - this would be the same over every version of RPI. On RPI 3 thoough, since Bluetooth is active though, it will use UART0 before us and our ZWave GPIO card would use UART1 which is a horrible port. 



# Disabling Bluetooth

1. Ensure you have the latest firmware by ```rpi-update```

No do this
```
sudo -s 
echo "dtoverlay=pi3-disable-bt" > /boot/config.txt
systemctl disable hciuart
```


