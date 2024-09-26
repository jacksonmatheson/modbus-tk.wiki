## Typical Usage of Modbus RTU Masters
This describes the purpose and instructions for a Modbus RTU Master.

> [!IMPORTANT]
> Requires PySerial for Modbus RTU
> Ensure this is installed: `python -m pip install PySerial`

Consider an instrument (slave) with Modbus RTU mode and address number 1 to which we are to communicate via a serial port with the name /dev/ttyUSB1, a baud rate of 9600, bytesize of 8, no parity and 1 stopbit. The instrument stores the measured temperature in register 289. For this instrument a temperature of 77.2 C is stored as (the integer) 772. To read this data from the instrument we do the following:

### Import the required modules:
    import serial    # Imports the PySerial module, required for communicating with serial devices.
    
    import modbus_tk
    import modbus_tk.defines as defines
    from modbus_tk import modbus_rtu     # import the modbus_rtu module

### Get the modbus_tk logger and enable it.
Create the logger for modbus, this can be used to later print logs and see verbose information.

    logger = modbus_tk.utils.create_logger("console")

### Create the master poller
Create the master poller, attaching it to the correct serial port, defining the settings and timeout.

For this, we need to create a PySerial object defined correctly, find more documentation on PySerial at [PySerial - ReadTheDocs](https://pyserial.readthedocs.io)

The serial.Serial object requires 6 parameters as follows:
- port: '/dev/ttyUSB1'
- baudrate: 9600
- bytesize: 7
- parity: 'N'  # This stands for none, there is also Even ('E') and Odd ('O')
- stopbits: 1
- xonxoff: 0  # this is optional.

This in code looks as follows:

    serial.Serial(
        port='/dev/ttyUSB1', 
        baudrate=9600, 
        bytesize=8, 
        parity='N', 
        stopbits=1, 
        xonxoff=0
        )

This creates the serial object, which is then passed into the modbus_tk.modbus_rtu.RtuMaster object as the first parameter, as follows, we will also assign this object the the variable `master` and set our timeout and increased verbosity:

    master = modbus_rtu.RtuMaster(
            serial.Serial(
                port='/dev/ttyUSB1', 
                baudrate=9600, 
                bytesize=8, 
                parity='N', 
                stopbits=1, 
                xonxoff=0
                )
        )

    master.set_timeout(5.0)    # Timeout in seconds. Increase or decrease this value as required. Default is 5.0s
    master.set_verbose(True)   # Increase the verbosity of the modbus_tk logger.


### Send a modbus request

Send a modbus request to a device at slave address `1` getting temperature data from holding register 228, lets assume for now that the temperature is currently 26.4degC on the device. Most modbus devices will store the value without a decimal and require the modbus master to perform division to obtain the actual value. In this case 26.4 will be stored as 264 and require us to divide by 10 to get the result 26.4degC. Review the documentation of the device you are communicating with foor more info on this.

### master.execute params:
`master.execute(slave_address, function_code, starting_register, data_length)`

    master.execute(1, defines.READ_HOLDING_REGISTERS, 228, 1)
    >> (264,)

This returns the raw values as a tuple, to get the actual temperature we need to access this value and divide by 10

    response = master.execute(1, defines.READ_HOLDING_REGISTERS, 228, 1)
    temperature = response[0] / 10
    print(temperature)
    >> 26.4

## All together

    import serial    # Imports the PySerial module, required for communicating with serial devices.
    
    import modbus_tk
    import modbus_tk.defines as defines
    from modbus_tk import modbus_rtu     # import the modbus_rtu module
    
    logger = modbus_tk.utils.create_logger("console")

    master = modbus_rtu.RtuMaster(
            serial.Serial(
                port='/dev/ttyUSB1', 
                baudrate=9600, 
                bytesize=8, 
                parity='N', 
                stopbits=1, 
                xonxoff=0
                )
        )
    master.set_timeout(5.0)    # Timeout in seconds. Increase or decrease this value as required. Default is 5.0s
    master.set_verbose(True)   # Increase the verbosity of the modbus_tk logger.
    response = master.execute(1, defines.READ_HOLDING_REGISTERS, 228, 1)
    print(response[0]/10)
    
    >> 26.4
    


