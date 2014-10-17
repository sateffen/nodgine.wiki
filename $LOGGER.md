<a name="module_$LOGGER"></a>
#$LOGGER
This is the Logger API for the nodgine module

**Members**

* [$LOGGER](#module_$LOGGER)
  * [$LOGGER.setLogFile(aFilename)](#module_$LOGGER.setLogFile)
  * [$LOGGER.writeToFile(aOption)](#module_$LOGGER.writeToFile)
  * [$LOGGER.writeToConsole(aOption)](#module_$LOGGER.writeToConsole)
  * [$LOGGER.setMinimumLogLevel(aMinLogLevel)](#module_$LOGGER.setMinimumLogLevel)
  * [$LOGGER.error(aMessage)](#module_$LOGGER.error)
  * [$LOGGER.warning(aMessage)](#module_$LOGGER.warning)
  * [$LOGGER.log(aMessage)](#module_$LOGGER.log)
  * [$LOGGER.debug(aMessage)](#module_$LOGGER.debug)

<a name="module_$LOGGER.setLogFile"></a>
##$LOGGER.setLogFile(aFilename)
With this function you can set the log file

**Params**

- aFilename `string` - The file, in which logentrys should be written, if writeToFile(true) is set. This path
should be absolute  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.writeToFile"></a>
##$LOGGER.writeToFile(aOption)
with this function you can set writing to file on or off

**Params**

- aOption `boolean` - Whether or not logentrys should be written to a file  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.writeToConsole"></a>
##$LOGGER.writeToConsole(aOption)
with this function you can set writing to console on or off

**Params**

- aOption `boolean` - whether or not logentrys should be written to the console  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.setMinimumLogLevel"></a>
##$LOGGER.setMinimumLogLevel(aMinLogLevel)
Sets the minimum log-level

**Params**

- aMinLogLevel `string` | `number`  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.error"></a>
##$LOGGER.error(aMessage)
This is the bind function, bind to enterLog

**Params**

- aMessage `string` - The message for the log  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.warning"></a>
##$LOGGER.warning(aMessage)
This is the bind function, bind to enterLog

**Params**

- aMessage `string` - The message for the log  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.log"></a>
##$LOGGER.log(aMessage)
This is the bind function, bind to enterLog

**Params**

- aMessage `string` - The message for the log  

**Returns**: `$LOGGER` - The instance itself  
<a name="module_$LOGGER.debug"></a>
##$LOGGER.debug(aMessage)
This is the bind function, bind to enterLog

**Params**

- aMessage `string` - The message for the log  

**Returns**: `$LOGGER` - The instance itself  
