# `ACM1602NI([slaveAddress])`
Init the ACM1602NI object. You needs to call `lcd.begin()` before using it.
## Parameters
 - slaveAddress (option): An I2C slave address number. If it's missing, default value (0x50) will be used.

# `lcd.begin()`
Init the LCD module via I2C communication.
## Parameters
 - lcd: An ACM1602NI object.

# `lcd.begin(cols, rows)`
It's for compatibility with Arduino's LiquidCrystal library. Use simple version: `lcd.begin()`.
## Parameters
 - lcd: An ACM1602NI object.
 - cols: The number of columns.
 - rows: The number of rows.

# Other APIs
See [Arduino's LiquidCrystal library reference](https://www.arduino.cc/en/Reference/LiquidCrystal)