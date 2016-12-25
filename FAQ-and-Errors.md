### 1. `zwave not ready after 30 seconds` error
Please see [also this issue](https://github.com/EugenMayer/home-assistant-raspberry-zwave/issues/5) - you might miss the NetworkKey in your [openzwave options.xml](https://github.com/EugenMayer/home-assistant-raspberry-zwave/blob/master/configuration/openzwave/options.xml#L11)

Also a possible cause is, that you did pick the wrong device please see the [configuration section](https://github.com/EugenMayer/home-assistant-raspberry-zwave/wiki/2.-Home-Assistant-Docker-Image)