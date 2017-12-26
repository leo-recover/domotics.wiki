# <a name="firmware_development"></a>Firmware development
## Overview

## Development Environment

## Modules
### Temperature Sensor (temp_sensor)
The temperature sensor used in the project is the [DS18B20](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf). The module temp_sensor will provide the following features:
- Initialization according to the user parameters;
- Temperature reading with a given sample rate;
- Force a temperature reading;
- Store a given number of temperature values.

Due to the 1-Wire driver implementation, this module will require a handler function which will be called periodically in order to perform its tasks in non-blocking way. This will add complexity since several steps are needed to perform a single operation such as temperature sensor initialization or starting a temperature conversion. 

## Drivers
### 1-Wire (onewire)
