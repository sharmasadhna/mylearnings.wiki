**I2C**
https://www.thegeekpub.com/18351/how-i2c-works-i2c-explained-simply/
https://opensourceforu.com/2015/01/writing-i2c-clients-in-linux/

1. hardware should enable i2c buses/lines, ex: hardware can have 4 i2c lines, out of which only 2 are enabled and 2 are disabled.
2. when kernel boots up, platform_devices are registered, 
3. i2c subsystem is part of platform devices
3. i2 devices (i2c subsystem) also gets registered (i2c_register_driver in drivers/i2c/i2c-core-base.c)
2. all the i2 devices on that particular bus are registered and then probed from the info from dts
3. all the devices present in device tree are registerd and probed when device and driver found.
