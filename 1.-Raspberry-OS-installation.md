Hypriot
-----

I have chose to use Hypriot as my docker-host. It is still debian based, it does use raspberrian as a base AFAICS.

1. Download the image from http://blog.hypriot.com/downloads/ like [this image](https://github.com/hypriot/image-builder-rpi/releases/download/v1.1.1/hypriotos-rpi-v1.1.1.img.zip)
2. Unzip it and dump the image on your SD card: `sudo dd if=hypriotos-rpi-v1.1.1.img out=/dev/disk3` (adjust image name and your /dev/disk3 device)

Brief description can be found at in [hyprios blog](http://blog.hypriot.com/getting-started-with-docker-and-mac-on-the-raspberry-pi/)
