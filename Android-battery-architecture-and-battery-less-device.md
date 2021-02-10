https://medium.com/@pal.mohit.singh/android-battery-architecture-code-and-additions-1db58c7aa086

**KERNEL:**

├── drivers/acpi/battery.c --> create sysfs entries for battery related info

**HAL :**

system/core/healthd/*
Read values from sysfs path

├── BatteryMonitor.cpp

void BatteryMonitor::init(struct healthd_config *hc) {

    ...

    std::unique_ptr<DIR, decltype(&closedir)> dir(opendir(POWER_SUPPLY_SYSFS_PATH), closedir);

    ...

**Native :**

frameworks/native/services/batteryservice$

├── Battery*

├── IBattery*

**Framework :**

— Battery stats related files are excluded.

/frameworks/base/core/java/android/os$

├── Battery*

frameworks/base/services/core/java/com/android/server$

├── BatteryService.java


**Writing Custom HAL:** 

Ex: Battery less devices

https://android.googlesource.com/platform/hardware/interfaces/+/master/health/2.0/README.md

device/x/x/health/HealthService.cpp

`#include <health2/service.h>`

`#include <healthd/healthd.h>`

`int main() { return health_service_main("default"); }`

`void healthd_board_init(struct healthd_config*) {}`

`int healthd_board_battery_update(struct android::BatteryProperties *props) {`

 `// return 0 to log periodic polled battery status to kernel log`

`if (! props->batteryPresent){`

`props->chargerAcOnline=true;`

`props->batteryPresent = true;`

`props->batteryStatus = android::BATTERY_STATUS_CHARGING;`

`props->batteryHealth = android::BATTERY_HEALTH_GOOD;`

`props->batteryFullCharge = 100;`

`props->batteryLevel = 100;`

`}`

`return 0;`

`}`


also changed: 
DEFAULT_PERIODIC_CHORES_INTERVAL_FAST & DEFAULT_PERIODIC_CHORES_INTERVAL_SLOW  from 60 to 30 seconds

periodic_chores_interval_fast, periodic_chores_interval_slow: intervals at which healthd wakes up to poll health state and perform periodic chores,
in units of seconds:

**periodic_chores_interval_fast**: is used while the device is not in suspend, or in suspend and connected to a charger (to watch for battery
overheat due to charging). The default value is 60 (1 minute). Value -1 turns off periodic chores (and wakeups) in these conditions.

**periodic_chores_interval_slow**: is used when the device is in suspend and not connected to a charger (to watch for a battery drained to zero
remaining capacity).  The default value is 600 (10 minutes).  Value -1 tuns off periodic chores (and wakeups) in these conditions.