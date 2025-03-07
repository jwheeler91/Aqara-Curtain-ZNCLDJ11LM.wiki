My current yaml:
```
esphome:
  name: kitchen-curtains
  friendly_name: Kitchen Curtains
  platform: ESP32
  board: mhetesp32minikit
  includes:
    - aqara_curtain_motor.h

# Enable logging
logger:

# Enable Home Assistant API
api:
  encryption:
    key: "REPLACED"

ota:
  - platform: esphome
    password: "REPLACED"

wifi:
  ssid: !secret wifi_kitchen_ssid
  password: !secret wifi_password
  fast_connect: True


uart:
  id: uart_bus
  rx_pin: GPIO17
  tx_pin: GPIO16
  baud_rate: 9600
  # debug:


custom_component:
  - id: curtain_component
    lambda: |-
      auto curtain_component = new AqaraCurtainComponent(id(uart_bus));
      return {curtain_component};


cover:
  - platform: custom
    lambda: |-
      return {get_curtain(curtain_component)};
    covers:
      - name: Curtains
        device_class: curtain


button:
- platform: template  # Esphome doesn't support custom buttons yet. Instead uses internal switch
  name: "Reset Calibration"
  entity_category: config
  on_press:
    - switch.turn_on: _button_reset_calibration


binary_sensor:
- platform: custom
  lambda: |-
    auto curtain = get_curtain(curtain_component);
    return {curtain->cal_sensor, curtain->is_manual};

  binary_sensors:
    - name: "Calibrated"
      entity_category: config
    - name: "Manual Interaction"
      entity_category: config


switch:
- platform: custom
  lambda: |-
    auto curtain = get_curtain(curtain_component);
    return {curtain->direction_switch, curtain->reset_cal_button};

  switches:
    - name: "Reverse Direction"
      entity_category: config
    - id: "_button_reset_calibration"
      internal: True  

```