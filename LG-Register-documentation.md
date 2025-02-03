## (0x01) Coil Register 

| Register | HA Address | Description | Values |
|----------|------------|-------------|--------|
| 00001 | switch.heating_cooling | Heating/Cooling | 0: OFF / 1: ON |
| 00002 | switch.dhw | DHW | 0: OFF / 1: ON |
| 00003 | switch.silent_mode | Silent Mode | 0: OFF / 1: ON |
| 00004 | switch.start_disinfection | Start Disinfection | 0: Stop / 1: Start |
| 00005 | switch.emergency_stop | Emergency Stop | 0: Normal / 1: Emergency |
| 00006 | switch.start_emergency_mode | Start Emergency Mode | 0: Stop / 1: Start |

## (0x02) Discrete Register 

| Register | HA Address | Description | Values |
|----------|------------|-------------|--------|
| 10001 | binary_sensor.water_flow | Water Flow | 0: OK / 1: Low |
| 10002 | binary_sensor.water_pump | Water Pump | 0: OFF / 1: ON |
| 10004 | binary_sensor.compressor | Compressor | 0: OFF / 1: ON |
| 10005 | binary_sensor.defrost_status | Defrost Status | 0: OFF / 1: ON |
| 10006 | binary_sensor.dhw_heating | DHW Heating | 0: Inactive / 1: Active |
| 10007 | binary_sensor.disinfection | Disinfection | 0: Inactive / 1: Active |
| 10008 | binary_sensor.silent_mode | Silent Mode | 0: Inactive / 1: Active |
| 10009 | binary_sensor.cooling_status | Cooling Status | 0: No Cooling / 1: Active |
| 10010 | binary_sensor.solar_pump | Solar Pump | 0: OFF / 1: ON |
| 10011 | binary_sensor.aux_heater_1 | Auxiliary Heater 1 | 0: OFF / 1: ON |
| 10012 | binary_sensor.aux_heater_2 | Auxiliary Heater 2 | 0: OFF / 1: ON |
| 10014 | binary_sensor.error_status | Error Status | 0: No Error / 1: Error |
| 10015 | binary_sensor.heating_cooling_emergency_mode | Heating/Cooling Emergency Mode | 0: Not Available / 1: Available |
| 10016 | binary_sensor.dhw_emergency_mode | DHW Emergency Mode | 0: Not Available / 1: Available |

## (0x04) Input Register 

| Register | HA Address | Description | Unit |
|----------|------------|-------------|------|
| 30001 | sensor.error_code | Error Code | |
| 30002 | sensor.operating_mode | Operating Mode | 0: Standby / 1: Cooling / 2: Heating |
| 30003 | sensor.water_inlet_temp | Water Inlet Temp. | 0.1 °C x10 |
| 30004 | sensor.water_outlet_temp | Water Outlet Temp. | 0.1 °C x10 |
| 30006 | sensor.dhw_temperature | DHW Temperature | 0.1 °C x10 |
| 30008 | sensor.room_air_temp_circuit_1 | Room Air Temp. Circuit 1 | 0.1 °C x10 |
| 30009 | sensor.flow_rate | Flow Rate | 0.1 l/min x10 |
| 30012 | sensor.energy_input_state | Energy Input State | |
| 30013 | sensor.outdoor_air_temp | Outdoor Air Temp. | 0.1 °C x10 |
| 30014 | sensor.water_pressure | Water Pressure | 0.1 bar x10 |
| 30025 | sensor.compressor_speed | Compressor Speed | Hz |

## (0x03) Holding Register 

| Register | HA Address | Description | Values |
|----------|------------|-------------|--------|
| 40001 | select.operating_mode_circuit_1_2 | Operating Mode Circuit 1/2 | 0: Cooling / 4: Heating / 3: Auto |
| 40002 | select.control_method_circuit_1_2 | Control Method Circuit 1/2 | 0: Water Outlet / 1: Water Inlet / 2: Room Air |
| 40003 | number.target_temp_circuit_1 | Target Temp. Circuit 1 | 0.1 °C x10 |
| 40006 | number.target_temp_circuit_2 | Target Temp. Circuit 2 | 0.1 °C x10 |
| 40009 | number.dhw_target_temp | DHW Target Temp. | 0.1 °C x10 |
| 40010 | select.energy_input_state | Energy Input State | Various Modes |
| 40024 | number.compressor_modulation | Compressor Modulation | 0: Not Used / 40-100: Modulation |

For products before Dec. 2023, energy registers (30037-30046) and compressor modulation (40024) are not available.
