# Scan: i2cdetect

>Usage: i2cdetect [-y] [-a] [-q|-r] I2CBUS [FIRST LAST]  
       i2cdetect -F I2CBUS  
       i2cdetect -l  
  I2CBUS is an integer or an I2C bus name  
  If provided, FIRST and LAST limit the probing range.

`i2cdetect 1` (_which pins??_)

# Write: i2cset

>Usage: i2cset [-f] [-y] [-m MASK] [-r] I2CBUS CHIP-ADDRESS DATA-ADDRESS [VALUE] ... [MODE]  
  I2CBUS is an integer or an I2C bus name  
  ADDRESS is an integer (0x03 - 0x77)  
  MODE is one of:  
    c (byte, no value)  
    b (byte data, default)  
    w (word data)  
    i (I2C block data)  
    s (SMBus block data)  
    Append p for SMBus PEC  

e.g. `i2cset 1 0x20 0 0xfa` Writes 0xFA to module 0 (_EEPROM or I/O?_)

# Read: i2cget

>Usage: i2cget [-f] [-y] I2CBUS CHIP-ADDRESS [DATA-ADDRESS [MODE]]  
  I2CBUS is an integer or an I2C bus name  
  ADDRESS is an integer (0x03 - 0x77)  
  MODE is one of:  
    b (read byte data, default)  
    w (read word data)  
    c (write byte/read byte)  
    Append p for SMBus PEC  

e.g. `i2cget 1 0x20` Reads from module 0 (echoes to stdout e.g. "0xfa" )
