# Адаптер (драйвер) ioBroker для работы с Zigbee-устройствами

Драйвер использует библиотеку https://github.com/zigbeer/zigbee-shepherd реализующую шлюз (координатор) Zigbee-сети на базе SoC TI CC253x (и другими).

## Подготовка оборудования

Устройства SoC TI CC253x должны быть прошиты специальной ZNP-прошивкой (Zigbee network processor).

[[Прошивка]]

## Поддерживаемые устройства

Проверена работа следующих устройств:

* JTYJ-GD-01LM/BW Xiaomi Smoke Alarm (detected, voltage)
* ZNCZ02LM Xiaomi Smart Power Plug (state, load power, in use)
* QBKG03LM Xiaomi Aqara Light Switch (left is on, right is on, click left, click right, click both)
* MFKZQ01LM Xiaomi Magic Cube Controller (shake, slide, flip90, flip180, tap, rotate, fall, wakeup, voltage)
* SJCGQ11LM Aqara Smart Water Sensor (detected, voltage)
* WXKG02LM Aqara Smart Light Switch Wireless (click left, click right, click both, voltage)
* WSDCGQ11LM Aqara Temperature Humidity Sensor (humidity, pressure, temperature, voltage)
* WSDCGQ01LM Aqara Temperature Humidity Sensor (humidity, temperature, voltage)
* MCCGQ11LM Aqara Window Door Sensor (contact, voltage)
* MCCGQ01LM Xiaomi Mi Smart Door/Window Sensor (contact, voltage)
* WXKG11LM Aqara Smart Wireless Switch (click, double click, voltage)
* WXKG01LM Xiaomi Smart Wireless Switch (click, double click, triple, long click, voltage)
* RTCGQ11LM Aqara Human Body Sensor (illuminance, occupancy, voltage)
* RTCGQ01LM Xiaomi Mi Smart IR Human Body Sensor (illuminance, occupancy, voltage)

**Особенности подключения некоторых устройств!**

При подключении (спаривании) нижеперечисленных устройств к координатору (шлюзу, стику):
1. скрепкой нажать на кнопку подключения на 5 секунд (датчик переходит в режим спаривания)
2. необходимо регулярно раз в 2-3 секунды нажимать скрепкой кнопку подключения, чтобы устройство оставалось активным до окончания подключения (или окончания отсчета).

* RTCGQ01LM Xiaomi Mi Smart IR Human Body Sensor 
* MCCGQ01LM Xiaomi Mi Smart Door/Window Sensor
* WXKG01LM Xiaomi Mi Smart Home Wireless Switch